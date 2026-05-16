# Ensaio Fotográfico com IA — Landing do Minicurso

Landing page que hospeda o minicurso gratuito **"Do Zero aos R$ 3.000 com IA"** (5 aulas).

## Sobre

Página única (`index.html`) com:

- Hero com identidade visual azul-petróleo e imagem de destaque (desktop e mobile)
- Seção explicando a proposta do minicurso
- 5 aulas com vídeo do YouTube embedado + descrição rica em HTML e materiais complementares por aula
- CTA final direcionando para o Instagram [@juliocastrex](https://instagram.com/juliocastrex)

## Estrutura

```
index.html          # página completa (HTML + CSS + JS inline)
assets/
  logo.webp         # logo da marca
  hero.png          # imagem do hero (desktop)
  hero-mobile.png   # imagem do hero (mobile)
.claude/launch.json # configuração de servidor de preview local
```

## Rodando localmente

Qualquer servidor estático serve. Exemplo com Python:

```bash
python -m http.server 5500
```

Acesse `http://localhost:5500`.
