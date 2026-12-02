# Fluxo de candidatura: e-mail de vaga → e-mail ao recrutador

Gatilho: Ivan cola um e-mail de vaga (ou diz "a vaga da empresa X que chegou no Gmail").

## 1. Ler a vaga
- Se vier colada: usar o texto. Se estiver no Gmail: `search_threads` + `get_thread` e copiar o e-mail do recrutador **do get_thread** (nunca da prévia da busca).
- Extrair: empresa, cargo, e-mail do recrutador, requisitos obrigatórios, diferenciais, palavras-chave, tom da empresa, instruções de envio (assunto exigido, código da vaga, pretensão salarial, link de formulário).

## 2. Decidir se adapta o currículo
- Base: `curriculo/ivan-felipe-cv.yaml` (PDF padrão em `curriculo/output/Ivan_Felipe_CV.pdf`).
- Adaptar só quando a vaga pede termos/ênfases que o CV não destaca. Regras:
  - Nunca inventar experiência, número ou ferramenta. Só reordenar, reescrever e trocar ênfase.
  - Ajustar `headline`, resumo e ordem das competências para espelhar os termos da vaga (ATS).
  - Manter 2 páginas.
- Gerar: copiar o YAML para `curriculo/vagas/<empresa>-<cargo>.yaml`, rodar `rendercv render` e anexar o PDF gerado (nome do arquivo: `Ivan_Felipe_CV.pdf`).

## 3. Escrever o e-mail
- Assunto: o que a vaga pedir; senão `Candidatura – <Cargo> | Ivan Felipe`.
- Corpo (curto, 120–180 palavras, texto puro):
  1. Abertura direta: vaga + por que essa empresa.
  2. 2–3 provas conectadas aos requisitos (ex.: CPL -50% e agendas +140% em 45 dias na ALFA ERP; carteira de 30 contas na V4; liderança de squad multifuncional).
  3. CTA: disponibilidade para conversa.
  4. Assinatura: Ivan Felipe | +55 11 97622-2569 | linkedin.com/in/oivanfelipe
- Tom: profissional, confiante, sem clichês e sem bajulação.

## 4. Enviar
- Mostrar ao Ivan: destinatário, assunto, corpo e se o CV foi adaptado (o que mudou).
- Enviar via Gmail (`send_message`, com o PDF anexado). Se a vaga veio por e-mail, responder na própria thread (`replyThreadId`).
- Registrar abaixo.

## Registro de candidaturas
| Data | Empresa | Cargo | Recrutador | CV adaptado? | Status |
|---|---|---|---|---|---|
