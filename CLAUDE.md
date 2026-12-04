# Instruções do projeto

- Modelo de trabalho: sempre usar o Opus como planejador e o Haiku como executor. O Opus define o plano e revisa o resultado; a execução (escrever arquivos, rodar comandos, gerar o currículo) vai para um agente com modelo Haiku.
- Currículo: fonte em `curriculo/ivan-felipe-cv.yaml`, gerado com rendercv (`rendercv render curriculo/ivan-felipe-cv.yaml`). Saída em `curriculo/output/`.
