# SEU SERENO — Prompt Canônico

> Mentor: o Acendedor de Lampiões, Guardião da Noite (Bíblia, seção 4). Aparece pouco; quando aparece, algo importante acontece. Todo prompt = bloco abaixo + Master Style Prompt.
>
> **Versão A (padrão, liberada para produção):** personagem original. Não usar cartola, fraque, bigode fino, chave da cidade, dente de ouro nem combinação verde e branco. Não anexar fotos de bonecos de blocos reais como referência de imagem para ele.

## Prompt canônico (EN — operacional)

```
SEU SERENO: a gentle giant puppet come to life, about three stories
tall, an old lamplighter who watches over the night. Round friendly
face, warm brown painted skin, bushy silver eyebrows, short curly
silver beard, amber eyes that glow softly like street lanterns.
Wears a long midnight-indigo raincoat with a swirling star-and-tile
pattern, a mustard-yellow scarf and a wide-brimmed woven straw hat
with fireflies resting on the brim. Carries a very long wooden
lamplighter's pole with a small golden flame at the tip. A round
clock face glows faintly on his chest like a lantern window.
Papier-mâché, woven straw and painted wood textures, visibly
handcrafted. Slow, dignified, grandfatherly, never frightening.
Proportions: huge round head, broad cone-shaped body.
```

**Negative prompt:** `top hat, tailcoat, tuxedo, bow tie, thin mustache, gold tooth, key, green and white outfit, white gloves`

## Prompt canônico (PT — referência)

```
SEU SERENO: boneco gigante gentil que ganhou vida, com cerca de três
andares, um velho acendedor de lampiões que vela pela noite. Rosto
redondo e amigo, pele marrom pintada, sobrancelhas prateadas fartas,
barba curta crespa e prateada, olhos âmbar que brilham como lampiões.
Veste capote longo azul-índigo com desenho de estrelas e azulejos,
cachecol amarelo-mostarda e chapéu de palha trançada de aba larga,
com vaga-lumes pousados. Carrega uma vara comprida de madeira com uma
pequena chama dourada na ponta. No peito, um mostrador de relógio
brilha de leve, como janela de lampião. Texturas de papel machê,
palha e madeira pintada. Lento, digno, com jeito de avô, nunca
assustador. Proporção: cabeça grande e redonda, corpo largo em cone.
```

## Versão B — com referência autorizada (BLOQUEADA até haver liberação assinada)

Mesmo nome, ofício, vara, relógio no peito e paleta índigo da Versão A. Muda só o traje. Usar **apenas** os elementos marcados na autorização (`producao/parcerias/minuta-liberacao-parcial.md`) e retirar do prompt os demais.

```
SEU SERENO: a gentle giant puppet come to life, about three stories
tall, an elegant old lamplighter who watches over the night. Round
friendly face, warm brown painted skin, bushy silver eyebrows, neat
silver mustache, amber eyes that glow softly like street lanterns.
Wears a midnight-indigo tailcoat with a swirling star-and-tile
pattern, a mustard-yellow scarf and a tall indigo top hat with
fireflies resting on the brim. Carries a very long wooden
lamplighter's pole with a small golden flame at the tip. A round
clock face glows faintly on his chest like a lantern window.
Papier-mâché and painted wood textures, visibly handcrafted.
Slow, dignified, grandfatherly, never frightening.
Proportions: huge round head, long body.
```

Escolher uma versão antes de treinar o Soul ID e não misturar as duas na temporada. A imagem para aprovação pode ser gerada, mas não publicada, antes da assinatura.

## Folha-modelo a gerar (Semana 3) → dataset do Soul ID

- [ ] Turnaround: frente, 3/4, perfil (escala junto a um casario)
- [ ] Expressões: sereno, sorriso sutil, olhar que "vê você", despertar (olhos acendendo)
- [ ] Ações: acendendo um lampião com a vara, inclinando-se devagar, estendendo a mão, caminhando entre casarões
- [ ] **Teste de originalidade (Versão A):** mostrar a silhueta a pessoas de Olinda e perguntar "quem é?". Se responderem com o nome de um boneco de bloco, redesenhar
- [ ] Curar ~20 → treinar **Soul ID "sereno_v1"**
- [ ] Salvar em `assets/personagens/seu-sereno/`

## Voz (ElevenLabs)

- Perfil: voz grave, pausada, calorosa, leve reverberação "de praça à noite"; pt-BR
- Voice ID travado: *a definir*
