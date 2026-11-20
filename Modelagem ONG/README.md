# Modelagem ONG

> Projeto da disciplina **Banco de Dados I** — Ciência da Computação, UDESC.

## Sobre

Modelagem de dados para uma ONG que cuida de animais e organiza adoções. Segundo o sumário executivo, a ONG precisa controlar os animais (ID, raça, espécie e idade aproximada), os canis (no máximo 3 animais por canil), as pessoas envolvidas (doadores e adotantes, com CPF, nome completo, CEP e telefone) e as consultas feitas por um veterinário especializado, que também orienta outros veterinários (mentoria).

## Conteúdo

1. **Sumário executivo**: descrição do minimundo.
2. **Modelo conceitual (DER)**, feito no brModelo:
   - Entidades: `Animal`, `Canis`, `Raça`, `Espécie`, `Consultas`, `Vacinações` e `Pessoas`, especializada em `Adotante`, `Veterinário` e `Doador`.
   - Relacionamentos: `Alocação` (animal × canil), `Raça do animal`, `Raça da espécie`, `Realiza` (consulta), `Recebe` (vacinação), `Adoção` (com data e status), `Interação` (com data), `Pessoa_Veterinário` e o autorrelacionamento `Mentoria` (mentor × mentorado).
3. **Dicionário de dados**: atributo, domínio, tamanho, restrições de integridade e descrição de cada tabela: Raças, Espécies, Animais, Canis, Vacinações, Consultas, Pessoas, Adotante, Veterinário, Doador, Adoção, Interação e Alocação.

## Tecnologias

- brModelo 3 (modelo conceitual)
- Microsoft Excel (dicionário de dados)

## Estrutura

```
Modelagem ONG/
├── (1)SumarioExecutivo.txt            # descrição do minimundo
├── (2)Conceitual.brM3                 # modelo conceitual (brModelo)
├── (3)DicionarioDados.xlsx            # dicionário de dados
├── imagem_2024-07-03_130049954.pdf    # imagem do diagrama conceitual
├── ONG.pdf                            # dicionário de dados em PDF (outra versão)
├── ONG_merged.pdf                     # versão anterior do sumário executivo
└── sodapdf-converted.pdf              # versão anterior do sumário executivo
```

## Como abrir

- `(2)Conceitual.brM3`: abra no [brModelo](https://github.com/chcandido/brModelo).
- `(3)DicionarioDados.xlsx`: abra no Excel, LibreOffice Calc ou Google Sheets.
- Para ver o diagrama sem instalar nada, abra `imagem_2024-07-03_130049954.pdf`.

## Autores

- Arthur Bertoli Silva
