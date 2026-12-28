# Invito Mio · Convites interativos

Convites digitais da **Invito Mio** ([@invito.mio](https://instagram.com/invito.mio)), publicados pelo GitHub Pages.

## Organização

```
invito-mio/
├── index.html            ← página inicial (lista dos modelos)
├── modelos/              ← convites de demonstração, para mostrar às clientes
│   ├── cerejinha-essencial/
│   ├── cerejinha-especial/
│   └── cerejinha-encantado/
└── clientes/             ← convites entregues (um por pasta)
    └── aaaa-mm-nome-tema/   ex.: 2027-03-alice-cerejinha
```

Cada convite é uma pasta com:

- `index.html`: o convite. Os dados ficam no bloco `CONVITE`, no fim do arquivo (data, local, WhatsApp, Pix, música).
- `img/`: as páginas exportadas do Canva (`pagina-1.webp`, `pagina-2.webp`...), com 1080 px de largura.

## Links

- Essencial: https://flaviarippel.github.io/invito-mio/modelos/cerejinha-essencial/
- Especial: https://flaviarippel.github.io/invito-mio/modelos/cerejinha-especial/
- Encantado: https://flaviarippel.github.io/invito-mio/modelos/cerejinha-encantado/

## Novo convite de cliente

1. Copie a pasta do modelo para `clientes/aaaa-mm-nome-tema/`.
2. Troque as imagens de `img/` pelas páginas do Canva da cliente (mesmos nomes).
3. Edite o bloco `CONVITE` no `index.html`.
4. O link fica `https://flaviarippel.github.io/invito-mio/clientes/aaaa-mm-nome-tema/`.
