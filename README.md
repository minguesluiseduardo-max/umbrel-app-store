# Minha Loja — Umbrel

Pacote comunitário não oficial do Suwayomi Server. Usa a imagem Docker oficial estável e o app_proxy do Umbrel (autenticação padrão do Umbrel). Porta externa: 14567; interna: 4567. A porta externa é diferente da instalação anterior no Portainer para evitar conflito com 4567.

## Instalação

Adicione a URL pública deste repositório em App Store > ... > Community App Stores > Add. Abra a loja e instale Suwayomi.

A instalação usa dados próprios. Antes de migrar, exporte um backup pelo Suwayomi anterior e preserve o volume antigo; backups da biblioteca podem não incluir capítulos baixados. Não publique arquivos pessoais, backups ou senhas neste repositório.

## Atualizações

A tag `stable` é móvel; o número no manifesto registra a versão estável conhecida na criação do pacote. Atualizações da loja exigem manutenção do manifesto e da imagem. Pacote não testado em um Umbrel real.

Referências: https://github.com/getumbrel/umbrel-community-app-store e https://github.com/Suwayomi/Suwayomi-Server-docker.
