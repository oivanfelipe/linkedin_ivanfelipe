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
- Corpo: apresentação rápida e construtiva (60–100 palavras, texto puro). Nada detalhado, sem números/resultados.
  1. Cumprimento + interesse na vaga.
  2. Quem é o Ivan em 1–2 frases (área de atuação e momento atual), conectado ao que a vaga busca.
  3. Currículo em anexo + disponibilidade para conversar.
  4. Fechar com "Abraço," — sem assinatura no corpo: enviar com a assinatura do Gmail (`includeSignature: true`).
- Tom: cordial, direto, confiante, sem clichês e sem bajulação.
- Conta de envio: sempre o Gmail pessoal ivanlippe@gmail.com.

## 4. Enviar
- Mostrar ao Ivan: destinatário, assunto, corpo e se o CV foi adaptado (o que mudou).
- Se o Ivan pedir, mandar antes um teste idêntico para ivanlippe@gmail.com.
- **Só enviar com autorização clara e explícita do Ivan** (ex.: "pode enviar", "envia"). Pedido de ajuste no texto NÃO é autorização: ajustar, mostrar a versão final e perguntar de novo.
- Exceção ao "sem resultado": se a vaga pedir explicitamente um exemplo de resultado, incluir uma frase curta com ele.
- Enviar via Gmail (`send_message`, com o PDF anexado). Se a vaga veio por e-mail, responder na própria thread (`replyThreadId`).
- Registrar abaixo.

## Registro de candidaturas
| Data | Empresa | Cargo | Recrutador | CV adaptado? | Status |
|---|---|---|---|---|---|
| 2026-12-03 | Uaipe | CMO B2B (100% remoto) | contato@uaipe.com.br | Sim (`curriculo/vagas/uaipe-cmo.yaml`) | Enviado |
| 2026-12-03 | Talent Group (cliente: rastreamento veicular) | Gerente de Marketing – vaga 11310 (híbrido, Zona Sul SP) | grazielle.prianti@talentgroup.com.br | Sim (`curriculo/vagas/talentgroup-11310-gerente-marketing.yaml`) | Enviado |
| 2026-12-04 | Principote | Coordenador de Marketing (Salvador) | vagasprincipote@gmail.com | Sim (`curriculo/vagas/principote-coordenador-marketing.yaml`) | Enviado |
