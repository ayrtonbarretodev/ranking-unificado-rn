<p align="center">
  <a href="https://ayrtonbarretodev.github.io/ranking-unificado-rn/">
    <img src="imagens/capa.png" alt="Ranking: DETRAN, IPERN e CEASA. Concurso Unificado do RN. Site independente, não oficial." width="100%">
  </a>
</p>

<p align="center">
  <a href="https://ayrtonbarretodev.github.io/ranking-unificado-rn/"><img src="https://img.shields.io/badge/site-no_ar-ffc23d?style=for-the-badge&labelColor=0b3c49" alt="Site no ar"></a>
  <img src="https://img.shields.io/badge/JavaScript-0b3c49?style=for-the-badge&logo=javascript&logoColor=ffc23d" alt="JavaScript">
  <img src="https://img.shields.io/badge/Firebase-0b3c49?style=for-the-badge&logo=firebase&logoColor=ffc23d" alt="Firebase">
  <img src="https://img.shields.io/badge/Tailwind_CSS-0b3c49?style=for-the-badge&logo=tailwindcss&logoColor=ffc23d" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/daisyUI-0b3c49?style=for-the-badge&logo=daisyui&logoColor=ffc23d" alt="daisyUI">
</p>

<p align="center">
  <strong>Descubra sua posição na fila de convocação e acompanhe quem pretende assumir.</strong><br>
  20 cargos · 7.722 pessoas · 13.052 posições
</p>

<p align="center">
  <a href="#recursos">Recursos</a> ·
  <a href="#como-responder">Como responder</a> ·
  <a href="#como-a-ordem-é-calculada">Ordem</a> ·
  <a href="#privacidade">Privacidade</a> ·
  <a href="#tecnologia">Tecnologia</a> ·
  <a href="#contato">Contato</a>
</p>

> [!IMPORTANT]
> **Site independente, não oficial.** A ordem é uma estimativa e não garante nomeação. Vale sempre o que sair no Diário Oficial e no site do Instituto Avalia.

## O problema

A lista oficial diz quem passou, mas não diz quem pretende assumir. Muita gente passou em mais de um cargo, e cada desistência faz a fila andar.

Neste site, cada pessoa informa se vai assumir, o moderador confirma a identidade, e todos veem como a fila fica.

## Telas

<table>
  <tr>
    <td width="33%"><img src="imagens/tela-inicio.png" alt="Tela inicial, com a busca por nome e as curiosidades das listas"></td>
    <td width="33%"><img src="imagens/tela-candidato.png" alt="Cartão do candidato, com posição, nota e outros cargos"></td>
    <td width="33%"><img src="imagens/tela-convocacao.png" alt="Ordem de convocação, com a resposta de cada pessoa"></td>
  </tr>
  <tr>
    <td align="center"><strong>Busca e curiosidades</strong></td>
    <td align="center"><strong>Cartão do candidato</strong></td>
    <td align="center"><strong>Ordem de convocação</strong></td>
  </tr>
</table>

<p align="center"><sub>Os nomes e as respostas destas imagens são fictícios.</sub></p>

## Recursos

| | Recurso | O que faz |
|:-:|---|---|
| 🔎 | **Busca por nome** | Mostra posição, nota e os outros cargos em que a pessoa passou |
| 📋 | **Ordem de convocação** | Intercala ampla concorrência, cotistas e PcD, como manda o edital |
| 🙋 | **Resposta do candidato** | Quer assumir, prefere outro cargo, está em dúvida ou não vai assumir |
| 🔄 | **Fila com as desistências** | Compara a ordem oficial com a fila sem quem desistiu |
| 🧮 | **Simulação** | Mostra quem entraria se mais pessoas fossem chamadas |
| 🔔 | **Avisos** | Mostra no site quando a posição muda e, para quem pedir, avisa por e-mail |
| 📊 | **Curiosidades** | Transforma os números das listas em pequenos gráficos |
| 🛡️ | **Painel do moderador** | Confirma identidades, marca convocados, retira nomes a pedido e baixa backup |

## Como responder

```mermaid
flowchart LR
    A["Busca o nome"] --> B["Entra com<br/>a conta Google"]
    B --> C["Escolhe<br/>a resposta"]
    C --> D["Envia vídeo ou foto do<br/>cartão do candidato"]
    D --> E{"Moderador<br/>confirma?"}
    E -- Sim --> F["Resposta entra<br/>no ranking"]
    E -- Não --> G["Nada é publicado"]
```

O vídeo ou a foto mostra o cartão do candidato e um código gerado pelo site, para dificultar que alguém responda no lugar de outra pessoa. Depois da confirmação, a resposta pode ser mudada a qualquer momento, sem confirmar de novo.

## Como a ordem é calculada

| Posição na convocação | Quem é chamado |
|---|---|
| 3ª e as terminadas em 3 ou 8 | Lista de cotistas |
| 4ª e as terminadas em 4 | Lista de PcD |
| Todas as outras | Ampla concorrência |

<details>
<summary><strong>Ver os detalhes da regra</strong></summary>

<br>

- Quem já foi chamado por uma lista não é chamado de novo por outra.
- Quando a lista de cotistas ou de PcD acaba, a vaga passa para a ampla concorrência.
- Quando alguém desiste, a vaga vai para a próxima pessoa da mesma lista. O edital não detalha esse ponto, então é uma suposição do site.
- Só as desistências confirmadas mexem na fila, e a ordem oficial continua sempre disponível.

</details>

## Privacidade

- **Dados públicos:** nomes e notas vêm das listas publicadas pelo concurso.
- **Nome opcional:** a resposta aparece ao lado do nome, a menos que a pessoa escolha não mostrar.
- **Sem identificar ninguém:** quem não mostra o nome entra apenas nos totais do cargo.
- **Nada de CPF ou senha:** o site não pede esses dados.
- **E-mail só com pedido:** quem quer avisos marca a opção, e pode desligar quando quiser.
- **Direito de sair:** quem pedir tem o nome trocado por "Nome retirado a pedido".

## Tecnologia

```mermaid
flowchart LR
    U["Celular ou<br/>computador"] --> P["GitHub Pages<br/>página e listas"]
    U --> L["Firebase Authentication<br/>entrada com Google"]
    U --> R{{"Regras de<br/>segurança"}}
    R --> F[("Cloud Firestore<br/>respostas")]
```

| Camada | Ferramentas |
|---|---|
| **Página** | HTML, CSS e JavaScript puro, em um único arquivo |
| **Visual** | Tailwind CSS, daisyUI, ícones Lucide e Simple Icons, fonte Plus Jakarta Sans |
| **Dados** | Firebase Authentication e Cloud Firestore |
| **Hospedagem** | GitHub Pages |

> [!NOTE]
> A configuração do Firebase que aparece no `index.html` é pública por natureza e não dá acesso de moderador. Quem pode ler ou alterar cada dado é definido pelas regras de segurança do Firestore.

### Arquivos

```text
ranking-unificado-rn/
├── index.html    site completo, já montado (não editar à mão)
├── config.js     contatos do moderador e dados do Pix
├── README.md     esta página
└── imagens/      capa e telas usadas aqui
```

## Contato

Achou um erro ou tem uma dica? Abra o [site](https://ayrtonbarretodev.github.io/ranking-unificado-rn/) e toque em **"Achou um erro ou tem uma dica?"**, no topo.

---

<p align="center">
  Feito por <a href="https://github.com/ayrtonbarretodev"><strong>Ayrton Barreto</strong></a>, candidato do concurso e moderador do site.
</p>
