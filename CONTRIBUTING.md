# Contributing Guidelines

<p align="center">
  <img src="https://img.shields.io/badge/CONTRIBUTIONS-OPEN%20TO%20COLLABORATION-b91c1c?style=for-the-badge&labelColor=18181b" alt="Contributions"/>
  <img src="https://img.shields.io/badge/STANDARD-DOCUMENTED%20%26%20TESTED-52525b?style=for-the-badge&labelColor=18181b" alt="Documented and tested"/>
</p>

# 🇧🇷 Português

## Sobre as contribuições

Este repositório reúne projetos pessoais, laboratórios de segurança e estudos técnicos em AWS, GCP e Security Engineering.

Contribuições, sugestões, correções e discussões técnicas são bem-vindas, desde que respeitem o escopo e as diretrizes deste repositório.

Antes de contribuir, consulte o [README](README.md) e a [Política de Segurança](SECURITY.md).

## Como contribuir

1. Verifique se já existe uma issue ou discussão sobre o assunto.
2. Abra uma issue para apresentar uma proposta, relatar um problema ou discutir uma melhoria.
3. Aguarde alinhamento sobre mudanças maiores antes de iniciar a implementação.
4. Faça um fork do repositório e crie uma branch específica para sua alteração.
5. Implemente e valide as mudanças.
6. Envie um Pull Request com a descrição das alterações e evidências relevantes.

## Padrão de branches

Utilize nomes descritivos:

| Prefixo | Finalidade |
|---|---|
| `feature/` | Novas funcionalidades ou experimentos |
| `fix/` | Correções |
| `docs/` | Documentação |
| `lab/` | Novos laboratórios |
| `refactor/` | Reorganização de código |

Exemplos:

```text
feature/aws-iam-lab
lab/gcp-security-monitoring
docs/project-documentation
fix/terraform-policy
```

## Documentação dos projetos

Cada projeto deve apresentar, conforme aplicável:

- Objetivo e escopo.
- Pré-requisitos e dependências.
- Arquitetura e componentes utilizados.
- Procedimentos de instalação e execução.
- Comandos e configurações relevantes.
- Testes e critérios de validação.
- Evidências sanitizadas.
- Limitações e riscos conhecidos.
- Procedimentos de limpeza dos recursos.

Não declare resultados que não tenham sido testados.

## Código e segurança

- Não envie credenciais, tokens, chaves privadas ou arquivos `.env`.
- Não inclua dados pessoais ou informações confidenciais.
- Utilize dados sintéticos em demonstrações.
- Não execute testes contra sistemas sem autorização.
- Documente permissões necessárias e impactos de execução.
- Inclua instruções para remover recursos cloud quando aplicável.

## Pull Requests

Um Pull Request deve:

- Ter um título claro e descritivo.
- Explicar o problema ou objetivo da alteração.
- Identificar arquivos e componentes modificados.
- Descrever testes realizados e resultados observados.
- Informar limitações ou pontos pendentes.
- Referenciar a issue relacionada, quando houver.

Alterações extensas de arquitetura devem ser discutidas antes da implementação.

## Licenças e atribuição

Respeite as licenças de ferramentas, bibliotecas, imagens e materiais externos.

Não remova créditos ou atribuições originais. Contribuições devem ter origem identificável e não podem incorporar material de terceiros sem autorização ou licença compatível.

---

# 🇺🇸 English

## About Contributions

This repository contains personal projects, security labs and technical studies focused on AWS, GCP and Security Engineering.

Contributions, suggestions, corrections and technical discussions are welcome, provided they follow the repository scope and guidelines.

Before contributing, review the [README](README.md) and [Security Policy](SECURITY.md).

## How to Contribute

1. Check whether an issue or discussion already exists.
2. Open an issue to propose an idea, report a problem or discuss an improvement.
3. Wait for alignment before starting major changes.
4. Fork the repository and create a dedicated branch.
5. Implement and validate your changes.
6. Submit a Pull Request describing the changes and relevant evidence.

## Branch Naming

Use descriptive branch names:

| Prefix | Purpose |
|---|---|
| `feature/` | New features or experiments |
| `fix/` | Bug fixes |
| `docs/` | Documentation |
| `lab/` | New security labs |
| `refactor/` | Code restructuring |

Examples:

```text
feature/aws-iam-lab
lab/gcp-security-monitoring
docs/project-documentation
fix/terraform-policy
```

## Project Documentation

Each project should include, where applicable:

- Objective and scope.
- Prerequisites and dependencies.
- Architecture and components.
- Installation and execution instructions.
- Relevant commands and configurations.
- Tests and validation criteria.
- Sanitized evidence.
- Known limitations and risks.
- Cloud resource cleanup procedures.

Do not claim results that have not been tested.

## Code and Security

- Never commit credentials, tokens, private keys or `.env` files.
- Do not include personal data or confidential information.
- Use synthetic data in demonstrations.
- Never test systems without authorization.
- Document required permissions and execution impact.
- Include instructions for removing cloud resources when applicable.

## Pull Requests

A Pull Request should:

- Have a clear and descriptive title.
- Explain the problem or objective.
- Identify modified files and components.
- Describe tests performed and observed results.
- Mention limitations or outstanding work.
- Reference the related issue, when applicable.

Major architectural changes should be discussed before implementation.

## Licensing and Attribution

Respect the licenses of external tools, libraries, images and materials.

Do not remove original credits or attribution. Contributions must have identifiable origins and must not incorporate third-party material without appropriate authorization or a compatible license.

---

**Maintainer:** Maria Luiza Franco  
**Repository:** [security-engineering-portfolio](https://github.com/malumf/security-engineering-portfolio)