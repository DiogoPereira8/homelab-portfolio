# Project 08 — Active Directory Administration: Users, Groups, OUs, Domain Join e File Share Permissions

> Continuação prática do projeto de Active Directory do homelab, realizada em dezembro de 2026.

## 1. Objetivo

Depois de instalar e validar **AD DS, DNS e DHCP** no [Projeto 03](../03-windows-active-directory/), avancei para a administração diária do domínio `homelab.local`.

Nesta fase, os objetivos foram:

1. Criar uma conta administrativa dedicada.
2. Criar grupos de segurança para administração e departamentos.
3. Organizar os computadores em **Organizational Units (OUs)**.
4. Definir uma convenção de nomes para os computadores.
5. Adicionar um cliente Windows 11 ao domínio.
6. Confirmar a criação e organização do objeto de computador no Active Directory.
7. Criar e publicar uma pasta partilhada por SMB, atribuindo acesso através de grupos do Active Directory.
8. Criar uma GPO para disponibilizar um atalho para os ficheiros partilhados aos utilizadores.
9. Validar o primeiro início de sessão de um utilizador do domínio e a alteração obrigatória da palavra-passe.

## 2. Ambiente utilizado

| Componente | Configuração |
|---|---|
| Domínio | `homelab.local` |
| NetBIOS | `HOMELAB` |
| Domain Controller / DNS / DHCP | `172.16.10.10` |
| Gateway planeado | `172.16.10.1` |
| Cliente Windows | `PC-TI-01` |
| Consola de administração | Active Directory Administrative Center |

Este projeto reutiliza a infraestrutura criada no Projeto 03. Os clientes do domínio devem utilizar o DNS interno do Domain Controller para localizar corretamente os serviços do Active Directory.

## 3. Estrutura lógica criada

A organização passou a separar contas, grupos e computadores por função.

```text
homelab.local
├── Utilizadores
│   └── admin.homelab
├── Grupos
│   ├── homelab_admin
│   ├── GG_Financeiro
│   ├── GG_RH
│   └── GG_IT
└── Computadores
    ├── Financeiro
    ├── Recursos Humanos
    └── TI
        ├── PC-TI-01
        └── PC-TI-02
```

A utilização de OUs permite organizar os objetos do domínio e, numa fase seguinte, ligar **Group Policy Objects (GPOs)** às OUs adequadas.

## 4. Conta administrativa dedicada

Criei a conta:

```text
admin.homelab
```

na OU **Utilizadores**.

A ideia é separar uma conta privilegiada das contas normais de utilização diária. Esta separação reduz a necessidade de utilizar credenciais administrativas em tarefas comuns.

Também criei o grupo:

```text
homelab_admin
```

como **Security Group** de âmbito **Global**, e adicionei `admin.homelab` como membro.

![Criação da conta administrativa admin.homelab](images/01-admin-account.webp)

*Figura 1 — Criação da conta administrativa dedicada `admin.homelab` na OU `Utilizadores`.*

![admin.homelab como membro de homelab_admin](images/04-admin-group-member.webp)

*Figura 2 — Confirmação de que `admin.homelab` foi adicionado como membro do grupo de segurança global `homelab_admin`.*

> **Nota de segurança:** a existência do grupo `homelab_admin` e a associação de `admin.homelab` estão documentadas nas capturas. Os privilégios efetivos dependem dos grupos nativos ou permissões a que `homelab_admin` estiver associado. Em ambientes reais deve aplicar-se o princípio do menor privilégio.

## 5. Grupos por departamento

Foram criados três grupos globais de segurança:

| Grupo | Departamento | Utilização prevista |
|---|---|---|
| `GG_Financeiro` | Financeiro | Permissões de ficheiros, filtragem de políticas e recursos do departamento |
| `GG_RH` | Recursos Humanos | Permissões de ficheiros, filtragem de políticas e recursos do departamento |
| `GG_IT` | TI | Recursos e políticas destinadas à equipa técnica |

A convenção `GG_` identifica **Global Groups**.

A utilização de grupos permite atribuir permissões a uma função ou departamento uma única vez. Depois, basta adicionar ou remover utilizadores dos grupos correspondentes, evitando configurar permissões diretamente em cada conta.

## 6. OUs para computadores

Dentro da OU **Computadores**, foram criadas três OUs:

- `Financeiro`
- `Recursos Humanos`
- `TI`

![OUs de computadores organizadas por departamento](images/06-computer-ous.webp)

*Figura 3 — OUs `Financeiro`, `Recursos Humanos` e `TI` criadas dentro da OU `Computadores`.*

### Convenção de nomes

Adotei uma convenção simples:

```text
PC-<DEPARTAMENTO>-<NÚMERO>
```

Exemplos:

```text
PC-TI-01
PC-TI-02
PC-RH-01
PC-FIN-01
```

Esta convenção permite identificar rapidamente a função e o departamento de cada equipamento.

## 7. Adicionar o Windows 11 ao domínio

O cliente Windows foi preparado com o nome:

```text
PC-TI-01
```

Para entrar no domínio, utilizei as propriedades do sistema:

```text
sysdm.cpl
→ Nome do Computador
→ Alterar
→ Domínio
→ homelab.local
```

Quando foram solicitadas credenciais com permissão para adicionar o computador ao domínio, utilizei a conta administrativa criada anteriormente.

![Confirmação da entrada no domínio homelab.local](images/12-domain-join-success.webp)

*Figura 4 — Confirmação “Bem-vindo ao domínio homelab.local”, demonstrando que o cliente foi adicionado ao domínio com sucesso.*

Depois da confirmação, o Windows indicou a necessidade de reiniciar o computador para aplicar a alteração.

### Pré-requisitos importantes

Antes de adicionar um Windows ao domínio, o cliente deve:

- conseguir comunicar com o Domain Controller;
- utilizar o DNS interno do domínio, neste laboratório `172.16.10.10`;
- resolver `homelab.local`;
- ter data e hora suficientemente sincronizadas para autenticação Kerberos;
- possuir credenciais com permissão para realizar a adesão.

## 8. Objeto do computador no Active Directory

Depois da adesão, o computador passou a existir como objeto no Active Directory.

O equipamento foi organizado na estrutura:

```text
Computadores
└── TI
    └── PC-TI-01
```

Esta organização será útil quando forem implementadas políticas diferentes por departamento.

Por exemplo:

```text
OU=TI
   ↓
GPOs de TI
   ↓
PC-TI-01
PC-TI-02
```

## 9. File Share, permissões e distribuição por GPO

Nesta fase foi criado um recurso partilhado no próprio Windows Server para testar um cenário semelhante ao de um **File Server** empresarial.

> Neste homelab, o Domain Controller está também a desempenhar temporariamente a função de File Server. Em produção, seria preferível separar estas funções num servidor membro dedicado.

### 9.1 Criação da pasta partilhada

Foi criada a pasta:

```text
E:\Share\share_file
```

e ativada a partilha SMB. Na configuração mais recente, o caminho de rede apresentado pelo Windows é:

```text
\\HOMELAB\share_file
```

A partilha permite que os utilizadores do domínio acedam ao mesmo recurso através da rede, sem depender do caminho local do disco do servidor.

### 9.2 Acesso através do grupo `GG_Global`

Em vez de conceder acesso individualmente a cada utilizador, foi utilizado o grupo de segurança:

```text
GG_Global
```

com permissão **Read** na partilha.

![Permissão de partilha atribuída através de grupo](images/13-share-permissions.webp)

*Figura 5 — Grupo `GG_Global` configurado nas Share Permissions com permissão `Read`.*

A lógica utilizada é:

```text
Utilizador do domínio
        ↓
     GG_Global
        ↓
  Share Permission
        ↓
\\HOMELAB\share_file
```

Isto simplifica a administração: para dar acesso a um novo utilizador, basta adicioná-lo ao grupo adequado, sem alterar diretamente as permissões da pasta para cada conta.

### 9.3 Share Permissions e NTFS Permissions

Num File Server Windows existem duas camadas de controlo:

1. **Share Permissions** — controlam o acesso quando o recurso é utilizado através da rede SMB.
2. **NTFS Permissions** — controlam o acesso diretamente no sistema de ficheiros.

A permissão efetiva resulta da combinação das duas. Nesta fase foi documentada principalmente a atribuição de acesso pela partilha; uma evolução futura será criar grupos de leitura e escrita dedicados e aplicar também permissões NTFS de forma mais granular.

### 9.4 GPO para disponibilizar um atalho aos utilizadores

Depois de publicar o recurso, foi criada a GPO:

```text
Atalho pastas partilhadas
```

A GPO foi ligada à OU:

```text
Utilizadores
```

e mantém **Authenticated Users** no *Security Filtering*, permitindo que os utilizadores abrangidos pela OU processem a política.

A configuração foi feita em:

```text
User Configuration
└── Preferences
    └── Windows Settings
        └── Shortcuts
```

Foi criado um shortcut chamado:

```text
Shared Files
```

com:

```text
Action: Update
Target type: File System Object
Location: Desktop
```

Nas capturas desta primeira implementação, o **Target path** aparece configurado como:

```text
\\Homelab-share
```

Mais tarde, após a reconstrução do servidor, a partilha foi documentada com o caminho `\\HOMELAB\share_file`. Isto mostra a evolução do laboratório e a necessidade de atualizar GPOs sempre que o nome do servidor ou o caminho SMB muda.

O objetivo da política é evitar configurar manualmente o acesso em cada computador: o utilizador inicia sessão no domínio e recebe automaticamente um atalho no ambiente de trabalho para o recurso de rede.

### 9.5 Primeiro login e alteração obrigatória da palavra-passe

Também foi validado o início de sessão do utilizador de domínio:

```text
HOMELAB\diogo.pereira
```

A conta estava configurada para obrigar a alteração da palavra-passe no primeiro login. O Windows apresentou a mensagem:

```text
É necessário alterar a palavra-passe do utilizador antes do início de sessão.
```

O utilizador introduziu a palavra-passe atual, definiu uma nova palavra-passe e recebeu a confirmação:

```text
A sua palavra-passe foi alterada.
```

Este teste confirmou o fluxo típico de onboarding:

```text
Administrador cria a conta
        ↓
Utilizador recebe password temporária
        ↓
Primeiro login no domínio
        ↓
Alteração obrigatória da password
        ↓
Sessão normal com credenciais pessoais
```

### 9.6 Fluxo completo implementado

No final, o funcionamento desta fase pode ser resumido assim:

```text
Active Directory
     ↓
Utilizador pertence ao grupo
     ↓
GPO aplicada à OU Utilizadores
     ↓
Atalho Shared Files no Desktop
     ↓
Partilha SMB no Windows Server
     ↓
Permissões definem o acesso
```

Esta implementação liga **Active Directory, grupos de segurança, Group Policy e File Sharing** num único fluxo administrativo.

## 10. Evolução para AGDLP

Para aproximar o laboratório de uma estrutura empresarial, a próxima evolução será utilizar o modelo **AGDLP**:

```text
Accounts
   ↓
Global Groups
   ↓
Domain Local Groups
   ↓
Permissions
```

Exemplo para o Financeiro:

```text
utilizador
    ↓
GG_Financeiro
    ↓
DL_Financeiro_RW
    ↓
\\Servidor\Financeiro
```

Desta forma, os grupos globais representam utilizadores/departamentos e os grupos Domain Local representam permissões sobre recursos.

## 11. Testes recomendados

Para validar esta fase podem ser utilizados comandos como:

```cmd
whoami
whoami /groups
echo %USERDOMAIN%
nltest /dsgetdc:homelab.local
gpresult /r
nslookup homelab.local
```

Também devem ser realizados testes funcionais:

- iniciar sessão com uma conta do domínio;
- confirmar que o computador aparece na OU correta;
- testar acesso permitido a uma partilha;
- testar acesso negado com um utilizador sem o grupo necessário;
- confirmar que alterações de pertença a grupos produzem o comportamento esperado após nova autenticação.

Estes comandos complementam as validações já documentadas: criação dos objetos, entrada no domínio, configuração da partilha, aplicação da GPO de atalhos e alteração obrigatória da palavra-passe no primeiro login.

## 12. Competências praticadas

Neste exercício pratiquei:

- administração de **Active Directory Domain Services**;
- criação e organização de utilizadores;
- criação de **Security Groups**;
- desenho de grupos por departamento;
- criação de **Organizational Units**;
- convenções de nomenclatura de equipamentos;
- adesão de Windows 11 a um domínio;
- gestão de objetos de computador;
- utilização de grupos para permissões;
- conceitos de permissões SMB e NTFS;
- criação e publicação de uma partilha SMB;
- atribuição de acesso através de grupos do Active Directory;
- criação e ligação de uma GPO à OU `Utilizadores`;
- criação de atalhos por Group Policy Preferences;
- validação do primeiro login e alteração obrigatória da palavra-passe;
- preparação para AGDLP.

## 13. Considerações de segurança

- Utilizar uma conta administrativa separada da conta de utilização diária.
- Evitar adicionar utilizadores diretamente a grupos altamente privilegiados sem necessidade.
- Atribuir permissões a grupos, não individualmente a cada utilizador.
- Aplicar o princípio do menor privilégio.
- Fazer backup/snapshot antes de alterações críticas de infraestrutura.
- Testar permissões com contas de departamentos diferentes.
- Não utilizar contas administrativas para navegação ou tarefas comuns quando isso não é necessário.

## 14. Estado atual

### Concluído

- [x] conta `admin.homelab` criada
- [x] grupo `homelab_admin` criado
- [x] `admin.homelab` associado ao grupo administrativo
- [x] grupos `GG_Financeiro`, `GG_RH` e `GG_IT` criados
- [x] OUs `Financeiro`, `Recursos Humanos` e `TI` criadas
- [x] convenção de nomes para computadores definida
- [x] `PC-TI-01` adicionado ao domínio `homelab.local`
- [x] objeto `PC-TI-01` organizado na OU de TI
- [x] pasta `share_file` criada e publicada por SMB
- [x] grupo `GG_Global` utilizado para controlar o acesso à partilha
- [x] GPO `Atalho pastas partilhadas` criada
- [x] GPO ligada à OU `Utilizadores`
- [x] shortcut `Shared Files` configurado através de Group Policy Preferences
- [x] primeiro login de utilizador do domínio validado
- [x] alteração obrigatória da palavra-passe validada

### Próximas etapas

- [ ] criar partilhas dedicadas para Financeiro, RH e TI
- [ ] configurar permissões NTFS com grupos dedicados
- [ ] implementar grupos Domain Local e modelo AGDLP
- [ ] atualizar o Target path da GPO para o caminho SMB definitivo do servidor atual
- [ ] mapear drives automaticamente através de GPO, além do shortcut já criado
- [ ] criar GPOs diferentes por departamento
- [ ] testar acessos permitidos e negados entre departamentos
- [ ] documentar os resultados dos testes

## 15. Próximo passo

A próxima fase será evoluir a integração já criada entre **Group Policy** e **File Server**, aplicando permissões mais granulares por departamento:

```text
Utilizador entra no domínio
        ↓
AD identifica grupo/departamento
        ↓
GPO é aplicada à OU
        ↓
Drive de rede é mapeada
        ↓
Permissões NTFS controlam o acesso
```

---

[Projeto 03 — Windows Server, AD DS, DNS e DHCP](../03-windows-active-directory/) · [Projeto pfSense](../07-pfsense-firewall-dhcp-dns/) · [Voltar aos projetos](../)
