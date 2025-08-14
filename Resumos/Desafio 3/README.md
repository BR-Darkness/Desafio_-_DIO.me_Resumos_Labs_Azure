# Tipos de Serviço de Nuvem

<br>

> Resumo dos conhecimentos adiquiridos ao decorrer das aulas e do Lab

<br>

## IaaS (*Infrastructure as a Service*)

- **Provedor cuida**: Data centers, hardware, rede, virtualização.
  
- **Cliente cuida**: Sistema operacional, middleware, aplicativos, dados, permissões e segurança interna.
  
- **Exemplo**: Alugar máquinas virtuais na nuvem (AWS EC2, Azure Virtual Machines).
  
- **Vantagem**: Flexibilidade para configurar como quiser sem precisar comprar servidores físicos.
  
- **Desvantagem**: Ainda exige conhecimento técnico para gerenciar sistemas e aplicações.

<br>

## **PaaS** (*Platform as a Service*)

- **Provedor cuida**: Infraestrutura + sistema operacional + plataforma de desenvolvimento.
  
- **Cliente cuida**: Código dos aplicativos, dados e gerenciamento de usuários.
  
- **Exemplo**: Hospedar um app sem gerenciar servidor (Google App Engine, Azure App Service).
  
- **Vantagem**: Mais foco no desenvolvimento, sem se preocupar com manutenção de servidores.
  
- **Desvantagem**: Menor controle sobre configurações e ambiente do servidor.
  
<br>

## **SaaS** (*Software as a Service*)

- **Provedor cuida**: Toda a pilha — infraestrutura, plataforma e software.
  
- **Cliente cuida**: Uso correto, gestão de usuários, configurações de acesso e segurança de dados.
  
- **Exemplo**: Gmail, Microsoft 365, Salesforce.
  
- **Vantagem**: Uso imediato, sem precisar instalar ou manter nada localmente.
  
- **Desvantagem**: Dependência total do provedor para disponibilidade e recursos.
  
<br>

## On-Premises (no local)

- **Tudo é seu**: Servidores, rede, armazenamento, sistema operacional, aplicativos, dados e segurança.
  
- **Você cuida de tudo**: manutenção física, backup, redundância, monitoramento, atualização de software e segurança contra ataques.
  
- **Vantagem**: Controle total sobre recursos e dados.
  
- **Desvantagem**: Alto custo de aquisição e manutenção, além de exigir equipe técnica especializada.
  
<br>

## Modelo de Responsabilidade Compartilhada:

<br>

| Modelo | Responsabilidade do Provedor | Responsabilidade do Cliente |
| ------ | ---------------------------- | --------------------------- |
| **On‑Premises** | *(nenhuma – não há provedor)* | Infraestrutura física, rede, virtualização, sistema operacional, apps, dados, usuários, permissões, backup, redundância |
| **IaaS** | Infraestrutura física, rede, virtualização | SO, apps, dados, firewall, permissões |
| **PaaS** | Infraestrutura + sistema operacional + plataforma | Dados, apps, usuários, permissões |
| **SaaS** | Toda a pilha de infraestrutura e software | Dados, usuários, configurações de acesso |

<br><hr><br>

## Links e Referencias:

- **Sobre o Bootcamp**: https://www.dio.me/bootcamp/gft-start-7-net
- **DIO.me**: https://www.dio.me/