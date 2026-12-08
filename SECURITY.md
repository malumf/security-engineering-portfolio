# Security Policy

<p align="center">
  <img src="https://img.shields.io/badge/SECURITY-POLICY-b91c1c?style=for-the-badge&labelColor=18181b" alt="Security Policy"/>
  <img src="https://img.shields.io/badge/SCOPE-CONTROLLED%20LABS-52525b?style=for-the-badge&labelColor=18181b" alt="Controlled Labs"/>
</p>

# 🇧🇷 Português

## Escopo

Este repositório contém projetos pessoais de Engenharia de Segurança, documentação técnica, scripts e ambientes de laboratório controlados.

Testes e demonstrações de segurança devem permanecer restritos a sistemas próprios ou ambientes para os quais exista autorização explícita.

Não fazem parte do escopo:

- Acesso não autorizado a sistemas de terceiros.
- Testes em infraestrutura de produção sem permissão.
- Coleta ou exposição de credenciais e informações pessoais reais.
- Exploração de serviços ou redes externas sem autorização.

## Comunicação de vulnerabilidades

Caso identifique uma vulnerabilidade em código ou configuração mantida neste repositório, comunique o problema de forma responsável.

1. Verifique se o problema afeta algum componente mantido neste repositório.
2. Descreva o componente afetado e o impacto potencial.
3. Inclua passos de reprodução ou uma prova de conceito em ambiente controlado.
4. Não inclua credenciais reais, informações pessoais ou dados sensíveis de terceiros.

**Não publique vulnerabilidades suspeitas em issues públicas do GitHub.**

Utilize o recurso de comunicação privada de vulnerabilidades do GitHub, caso esteja habilitado neste repositório. Se não estiver disponível, entre em contato com a mantenedora por um canal privado indicado no perfil do GitHub.

Conceda um prazo razoável para investigação antes de divulgar detalhes técnicos publicamente.

## Segurança dos laboratórios

Todos os experimentos devem seguir estas regras:

- Utilizar ambientes isolados ou controlados.
- Obter autorização antes de testar sistemas e redes.
- Utilizar identidades, logs, datasets e credenciais sintéticas.
- Evitar testes destrutivos fora de ambientes descartáveis.
- Remover recursos cloud temporários após os experimentos.
- Nunca versionar segredos, API keys, tokens, chaves privadas ou configurações sensíveis.

## Recursos cloud

Os laboratórios de AWS e GCP podem criar recursos sujeitos a cobrança.

Cada projeto cloud deve documentar:

- Serviços e recursos criados.
- Permissões e configurações de IAM necessárias.
- Custos estimados, quando conhecidos.
- Procedimentos para limpeza e exclusão dos recursos.

Interromper um serviço não significa necessariamente interromper sua cobrança.

## Dependências de terceiros

Os projetos podem utilizar ferramentas, bibliotecas, imagens e materiais externos.

As licenças originais e exigências de atribuição devem ser respeitadas. Vulnerabilidades em softwares de terceiros devem ser comunicadas aos respectivos mantenedores, pelos canais de divulgação responsáveis.

## Versões suportadas

Este é um repositório pessoal de portfólio e laboratórios. Atualmente, não existem versões formais ou compromissos de suporte garantido.

Correções de segurança serão avaliadas para projetos em manutenção ativa, a critério da mantenedora.

---

# 🇺🇸 English

## Scope

This repository contains personal Security Engineering projects, technical documentation, scripts and controlled lab environments.

Security testing and demonstrations must remain within systems owned by the repository author or environments for which explicit authorization has been granted.

The following activities are outside the scope:

- Unauthorized access to third-party systems.
- Testing production infrastructure without permission.
- Collection or exposure of real credentials or personal information.
- Exploitation of external services or networks without authorization.

## Vulnerability Reporting

If you identify a vulnerability in code or configurations maintained in this repository, please report it responsibly.

1. Check whether the issue affects a component maintained in this repository.
2. Describe the affected component and potential impact.
3. Include reproducible steps or a proof of concept using a controlled environment.
4. Do not include real credentials, personal information or sensitive third-party data.

**Do not disclose suspected vulnerabilities through public GitHub issues.**

Use GitHub's private vulnerability reporting feature if it is enabled for this repository. If private reporting is unavailable, contact the maintainer through a private channel linked from the GitHub profile.

Please allow reasonable time for investigation before publicly disclosing technical details.

## Lab Safety

All experiments must follow these rules:

- Use isolated or controlled environments.
- Obtain authorization before testing systems and networks.
- Use synthetic identities, logs, datasets and credentials.
- Avoid destructive testing outside disposable lab environments.
- Remove temporary cloud resources after completing experiments.
- Never commit secrets, API keys, access tokens, private keys or sensitive configurations.

## Cloud Resources

AWS and GCP labs may create billable resources.

Each cloud project should document:

- Services and resources created.
- Required permissions and IAM configuration.
- Expected costs, where known.
- Cleanup and resource deletion procedures.

Stopping a service does not necessarily stop its associated charges.

## Third-Party Dependencies

Projects may use external tools, libraries, images and reference materials.

Their original licenses and attribution requirements must be respected. Security issues in third-party software should be reported to the respective maintainers through their established responsible disclosure channels.

## Supported Versions

This is a personal portfolio and lab repository. There are currently no formal release versions or guaranteed support commitments.

Security fixes will be considered for actively maintained projects at the maintainer's discretion.

---

**Maintainer:** Maria Luiza Franco  
**Repository:** [github.com/malumf/security-engineering-portfolio](https://github.com/malumf/security-engineering-portfolio)