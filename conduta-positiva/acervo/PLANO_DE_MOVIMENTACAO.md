# Plano de movimentação do acervo (`/acervo`)

> Gerado em 30/11/2026 a partir do inventário completo do Drive.
> Planilha com os 144 itens, link, novo nome e destino: **Drive › 02 - CONDUTA POSITIVA › 00 - LEIA-ME ›
> "Inventário do Acervo — Conduta Positiva (30-11-2026)"** (cópia em `INVENTARIO_ACERVO.csv`).

## Por que eu não movi os arquivos

A conta conectada tem acesso **somente de leitura** aos arquivos existentes (`canEdit: false`,
`canMoveItemWithinDrive: false`). Consegui **criar** pastas e arquivos novos, mas não mover, renomear
nem apagar os antigos. A execução abaixo é manual (≈ 1h30 no navegador) — ou dê permissão de
**Editor** à conta conectada e eu faço.

## O que eu já fiz no Drive

| Ação | Onde |
|---|---|
| Criei `00 - LEIA-ME` + planilha de inventário | 02 - CONDUTA POSITIVA |
| Criei `02 - Identidade Visual` (o número 02 estava vago) | 02 - CONDUTA POSITIVA |
| Criei `09 - Autoral` | 02 - CONDUTA POSITIVA |
| Criei `99 - Duplicatas (conferir e apagar)` | 02 - CONDUTA POSITIVA |
| Criei `Cortes para Redes (9x16)` | 04 - Vídeos - Conduta Positiva |

## Estrutura final (respeitando a numeração que já existia)

```
02 - CONDUTA POSITIVA/
├── 00 - LEIA-ME                 ← inventário (criado)
├── 01 - Comercial e Media Kit   (já existia)
├── 02 - Identidade Visual       ← criado (vazio: falta logo/artes)
├── 03 - Fotos Oficiais          (já existia)
├── 04 - Vídeos - Conduta Positiva
│   ├── Brutos/  Editados/       ← criar ao mover
│   ├── Cortes para Redes (9x16) ← criado
│   └── Vídeos - LEGADO          (já existia → esvaziar)
├── 05 - Repertório              (já existia)
├── 06 - Rider e Ficha Técnica   (já existia)
├── 07 - Documentação Restrita   (já existia)
├── 08 - Contratos e Editais     (já existia)
├── 09 - Autoral                 ← criado
├── 99 - Duplicatas              ← criado
└── Gravação hitala conduta      (→ mover para 04/Brutos e 03/Fotos)
```

## Passo a passo (na ordem)

1. **Duplicatas (32 itens, 6,6 GB):** na planilha, filtre `status = DUPLICATA`, abra cada link e
   arraste para `99 - Duplicatas`. Depois de conferir (a coluna `duplicata_de` mostra a cópia que fica),
   apague. Maiores ganhos: 2 cópias extras de *Tempos Modernos* (1,8 GB cada), *Conduta positiva 1.mp4*
   (624 MB), 3 media kits (15 MB cada), 10 fotos repetidas da Pasta Histórica.
2. **Evento CMB (13 vídeos):** criar `04/Brutos/2025-10 - Evento CMB` e mover os brutos; aftermovie e
   *Descobridor dos 7 Mares* vão para `04/Editados`.
3. **Gravação hitala (43 arquivos de 18/11/2026):** MP4 → `04/Brutos/2026-11 - Gravação Hitala`;
   HEIC → `03/2026-11 - Gravação Hitala`. Os HEIC não abrem bem no Windows/editores: converta para JPG
   (Google Fotos ou exportação do iPhone).
4. **Hard Rock, Beach Run, Escargot, acústico:** para `04/Editados` com os nomes da planilha.
5. **Autoral:** *Letras Saimonn Rocha.docx*, *O sol da estação 2.mp4*, *Mais Forte*, *É Sempre Assim* e
   *Revelação* → `09 - Autoral` (subpastas `Letras` e `Clipes`).
6. **Fotos:** ensaio Marcelo Meireles (26/10/2018) → `03/2018-10 - Ensaio Marcelo Meireles`;
   *_MG_xxxx* e *Dia do Rock* → `03` (informar evento/data/fotógrafo).
7. **Repertório:** manter só *Repertório - OFICIAL 2025*; a versão de dez/2023 (8,7 MB, Pasta
   Histórica) vai para `05 - ARQUIVO E VERSÕES ANTIGAS` como versão antiga.
8. **Anexos de edital** (Anexo I, III, IV — modelos) → `08 - Contratos e Editais/Modelos e anexos`.
9. **Renomear** cada arquivo oficial com a coluna `novo_nome`.
10. **Outra banda:** 3 vídeos da Yrden estão em *Vídeos para MKT HRC* — mover para a pasta da Yrden.

## Itens restritos (não listados de propósito)

29 arquivos em pastas de documentos pessoais (RG/CPF, anexos por integrante, documentação da
empresa, dados de integrantes) **não entraram no inventário e não foram abertos**. Ação:
- Reunir tudo em `07 - Documentação Restrita` (inclusive a pasta *"Conduta Positiva RG - CNH - CPF"*,
  que está em *Documentação Bandas*).
- Em *Compartilhar*, deixar acesso só para quem precisa; nenhum "qualquer pessoa com o link".

## Pendências de informação (para completar a planilha)

- Evento/data/fotógrafo das fotos `_MG_1167…1229` e *Dia do Rock*.
- Evento dos vídeos de câmera `00019…00025.MTS` (fev/2023).
- O que foi a "Gravação hitala" (local, músicas gravadas, quem filmou).
- Créditos de vídeo do Evento CMB e do Hard Rock.
