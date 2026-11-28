# Tutorial para os Ingressantes de 2027 · Guia de sobrevivência em PTIC

Carta interativa em forma de página web, escrita por **Guilherme** (aluno quase no 2º ano)
para os calouros do **1º ano de Desenvolvimento de Sistemas da ETEC Sebrae**, sobre a
disciplina de **PTIC** — com um tutorial rápido de **IA Tradicional vs. IA Generativa**,
conselhos de sobrevivência e uma declaração de uso de IA no final.

Todo o conteúdo está em uma única página, em português, com visual de "caderno/cartinha"
(papel quadriculado, marca-texto animado, selos de correio, post-its na rolha e um boné
interativo 🧢).

---

## 📁 Estrutura do repositório

| Arquivo | O que é |
|---|---|
| `carta-ptic/index.html` | **Página final, pronta para abrir.** Arquivo único e autocontido: HTML + CSS + JS + as 4 fontes embutidas em base64 (não precisa de internet). É só dar dois cliques nele. |
| `carta-ptic/src.html` | **Fonte legível/editável.** Idêntica ao `index.html`, mas sem as fontes embutidas — no lugar delas há o marcador `/*FONTS*/`. Melhor arquivo para editar o conteúdo. |
| `carta-ptic/fonts.css` | As 4 fontes (`Caveat`, `Nunito` normal/itálico, `Shantell Sans`) em `@font-face` com woff2 em base64. |
| `uploads/` | Capturas de tela de referência da página renderizada (hero, selos, comparação das IAs, ferramentas). Não são usadas pelo código — são só registro visual. |

## ▶️ Como visualizar

**Jeito mais simples:** abra `carta-ptic/index.html` direto no navegador (funciona offline,
inclusive via `file://`).

**Com um servidor local** (a partir da raiz do repositório):

```bash
python3 -m http.server 8080
# depois acesse http://localhost:8080/carta-ptic/
```

## 🔧 Como editar e regenerar o `index.html`

1. Edite o conteúdo em `carta-ptic/src.html` (é a versão sem as fontes, fácil de ler).
2. Regenere o `index.html` reinjetando as fontes no marcador `/*FONTS*/`:

```bash
python3 -c "
src  = open('carta-ptic/src.html',  encoding='utf-8').read()
css  = open('carta-ptic/fonts.css', encoding='utf-8').read()
open('carta-ptic/index.html', 'w', encoding='utf-8').write(src.replace('/*FONTS*/', css))
"
```

O `index.html` é exatamente `src.html` com `/*FONTS*/` trocado pelo conteúdo de
`fonts.css` (relação confirmada byte a byte). Não edite o `index.html` à mão — ele é
gerado e tem ~360 KB por causa das fontes em base64.

## ✨ O que tem na página

- **Hero** com sumário em ficha indexada e título com círculo desenhado à mão;
- **A carta** (papel de carta com selo e carimbo "Correio PTIC");
- **Como é a matéria** — post-its por bimestre (Word/Genially, Excel, pensamento
  computacional, banco de dados/IA/currículos);
- **Tutorial de IA** — IA Tradicional vs. Generativa, com duas demonstrações
  interativas: simulação de "corretor automático" (probabilidade da próxima palavra) e
  animação em `<canvas>` de ruído virando um desenho (difusão passo a passo), além de
  lista de ferramentas, prós/contras e checklist de uso ético;
- **Conselhos** em mural de rolha, com o **boné interativo** (pra frente / pra trás / de
  lado — com confete 🎉);
- **Final** com frase de encorajamento, assinatura e declaração de uso de IA.

Tudo é HTML/CSS/JS puro — **zero dependências externas** e nenhuma requisição de rede.
Há suporte básico a acessibilidade (`aria-*`, `aria-live`, contraste) e respeito a
`prefers-reduced-motion`.

## ✅ Verificações feitas

- HTML balanceado (parser), âncoras do sumário e `id`s referenciados pelo JS todos
  resolvidos;
- Sintaxe do JavaScript validada com Node (nos dois arquivos);
- As 4 fontes embutidas têm assinatura woff2 válida e são **idênticas** às de
  `fonts.css`;
- `index.html` regenerado a partir de `src.html + fonts.css` é idêntico byte a byte ao
  versionado;
- Página servida e acessível (HTTP 200) via servidor local.

---

Feito com carinho por **Guilherme** — boa sorte, calouro(a)! 💙
