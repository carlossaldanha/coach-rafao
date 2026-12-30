# Coach Rafão - Site Satírico de Coaching CS2

## Descrição
Site satírico de coaching para CS2 (Counter-Strike 2) criado para "trolar" o amigo Rafão. O site apresenta o "Coach Rafão" como um IGL que morre primeiro e depois vira coach do time.

## URL Publicada
https://carlossaldanha.github.io/coach-rafao/

## Repositório GitHub
https://github.com/carlossaldanha/coach-rafao

## Estrutura do Projeto
```
Coach-Rafao/
├── coach_rafao_site.html    # Site principal (single-file, ~8MB)
├── rafao_person_b64.txt     # Foto do Rafão (base64)
├── rafao_banner_b64.txt     # Banner panorâmico (base64)
├── rafao_logo_b64.txt       # Logo (base64)
├── rafao_img2/3_b64.txt     # Imagens auxiliares (base64)
├── about_img2_b64.txt       # Imagem "Sobre" (Coach com plano)
├── steam_comment_1-6_b64.txt # Screenshots de comentários Steam
├── kd_match_1-6_b64.txt     # Scoreboards de partidas
├── live_image_b64.txt       # Screenshot de live
└── README.md                # Esta documentação
```

## Seções do Site
1. **Hero** - Apresentação do Coach Rafão
2. **Stats** - Estatísticas do coach (22k no card, 10k na mira, etc.)
3. **Calls** - Cards com as calls famosas do Rafão (9 cards)
4. **Música** - Letra completa + player de áudio (Rafao.mp3)
5. **KD das Partidas** - 6 scoreboards de partidas
6. **Lives** - Screenshot de live com skin exclusiva
7. **Avaliação dos Alunos** - 6 screenshots de comentários Steam
8. **Sobre o Coach Rafão** - Descrição + 2 imagens
9. **Contato** - WhatsApp, localização, horário, Google Maps
10. **Footer** - Créditos (Desenvolvido por z3r0 e 7)

## Funcionalidades
- Lightbox com zoom (scroll, botões +/−/1:1, pinch-to-zoom)
- Music player customizado (play/pause, progress bar, seek, time display, volume slider + mute com persistência em localStorage)
- Menu hamburger responsivo
- Formulário de contato (redireciona para WhatsApp)
- WhatsApp com mensagem pré-preenchida
- Google Maps embed (Campo Grande/MS)
- Animações de reveal (IntersectionObserver)
- Build Crew animation (section-by-section)

## Tecnologias
- HTML5 single-file
- CSS3 (variáveis, grid, flexbox, media queries)
- JavaScript vanilla
- Base64 embedded images/audio
- GitHub Pages (hosting gratuito)

## Contato
- WhatsApp: +55 (67) 9248-4262
- Steam: https://steamcommunity.com/id/rafaoninja/
- Localização: Campo Grande/MS

## Créditos
- Desenvolvido por z3r0 (https://steamcommunity.com/id/z3r0Brabo/) e 7 (https://steamcommunity.com/id/Se7en0/)
- Hospedagem: GitHub Pages
- Criado com auxílio do Hermes Agent

## Histórico de Atualizações
- 2026-11-25: Criação inicial do site
- 2026-11-25: Integração de WhatsApp, música, imagens Steam
- 2026-11-25: Adição de KD scoreboards e Lives
- 2026-11-25: Otimização mobile e acessibilidade
- 2026-11-25: Correção de 36 bugs (HTML, CSS, JS, a11y, perf)
- 2026-11-25: Restauração de efeitos neon/glow
- 2026-11-25: Organização em projeto Coach-Rafao
- 2026-12-30: Player de música ganhou controle de volume (slider + botão mudo, valor salvo em localStorage)
