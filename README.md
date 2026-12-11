# Trilha Python DIO

> Estudos e exercícios da **Trilha Python** da
> [Digital Innovation One (DIO)](https://www.dio.me/).

## Sobre o projeto

Este repositório é um **fork** do projeto oficial
[digitalinnovationone/trilha-python-dio](https://github.com/digitalinnovationone/trilha-python-dio),
usado para acompanhar as aulas e praticar os conceitos da linguagem Python.

Cada pasta numerada corresponde a um módulo da trilha e reúne os scripts e
desafios feitos durante o curso. O conteúdo original pertence à DIO; este fork
serve como registro pessoal de estudo.

## Conteúdo

| Pasta | Tema |
| --- | --- |
| `00 - Fundamentos` | sintaxe, tipos, variáveis, operadores, condicionais e repetição |
| `01 - Estrutura de dados` | listas, tuplas, conjuntos e dicionários |
| `02 - Programação Orientada a Objetos` | classes, herança e encapsulamento |
| `03 - Decoradores, Iteradores e Geradores` | funções de alta ordem e geradores |
| `04 - Data e hora` | manipulação de datas com `datetime` |
| `05 - Manipulação de arquivos` | leitura e escrita de arquivos |
| `06 - Gerenciamento de pacotes e boas práticas` | ambientes virtuais, `pip` e organização |
| `07 - Banco de dados` | integração com banco de dados |
| `11 - Desenvolvimento de APIs com Flask` | criação de APIs com Flask |
| `12 - Desenvolvimento fullstack com Django` | aplicação web com Django |
| `13 - APIs Assíncronas com FastAPI` | APIs assíncronas com FastAPI |

## Como usar

Pré-requisitos: **Python 3** instalado.

```bash
git clone https://github.com/karniello/trilha-python-dio.git
cd trilha-python-dio

# exemplo
python "00 - Fundamentos/primeiro_programa.py"
```

Recomendado criar um ambiente virtual antes de rodar os módulos com
dependências externas (Flask, Django, FastAPI):

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# Linux/macOS
source .venv/bin/activate
```

Cada módulo pode ter dependências próprias — instale conforme o `requirements.txt`
ou as instruções da aula.

## Créditos

- Conteúdo e material original: [Digital Innovation One](https://github.com/digitalinnovationone/trilha-python-dio).
- Este fork é mantido por [Apio Carniello e Silva](https://github.com/karniello)
  apenas para fins de estudo.

## Versionamento

Repositório de estudos, sem releases formais. O acompanhamento é feito pelos
commits na branch `main`.

## Licença

Consulte o [repositório original](https://github.com/digitalinnovationone/trilha-python-dio)
para os termos de licença do conteúdo.
