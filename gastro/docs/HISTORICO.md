# gastro — histórico e handoff para sessão local

Branch: `claude/serene-thompson-lljz98` (repo `sumi-join/coletivo-app`, pasta `gastro/`)

## 1. Visão do produto (pedido original)
Inventariar todos os posts de influenciadores de comida. Processar vídeos e comentários e
estruturar tudo com base em curadoria. Ser a evolução do 50Best.
- Restaurante com mais comentários positivos
- Prato com mais comentários positivos
- Reconhecimento facial para entender a emoção do influenciador comendo o prato, e usar o TRIBE v2 (Meta)
  para entender o processamento cerebral
- No fim: mapa da gastronomia com melhores pratos, bares, restaurantes, docinhos e cafés
- Piloto: **Rio de Janeiro**

## 2. O que já foi feito (commitado e enviado na branch)
- `gastro/README.md`: pipeline em 7 etapas (ingest, extract, sentiment, emotion, score, curadoria, mapa)
- `gastro/db/schema.sql`: Postgres + PostGIS (criadores, venues, pratos, posts, comentários, emoção, scores)
- `gastro/pipeline/scoring.py` + `test_scoring.py`: ranking pelo limite inferior de Wilson (2 testes passam)
- `gastro/pipeline/ingest_apify.py`: lê exports JSON do Apify, normaliza e faz hash do autor do comentário
- `gastro/pipeline/extract.py`: Claude extrai restaurante, prato, categoria, bairro, preço e sentimento
  (filtra spam e sorteio). Precisa de `ANTHROPIC_API_KEY`. **Não foi rodado** (sem dados nem chave).
- `gastro/web/index.html`: protótipo do mapa (Leaflet) com dados FICTÍCIOS de exemplo
- `gastro/docs/METODOLOGIA.md`: ranking, riscos, legal, próximos passos

## 3. Visão crítica (resumo)
1. Emoção pelo rosto vale pouco: influenciador atua para a câmera. Usar só como feature auxiliar, peso baixo.
2. Rosto = dado sensível na LGPD. Só com consentimento do criador; guardar apenas score agregado.
3. TRIBE v2: **não consegui ler o post** (ai.meta.com bloqueado na sessão na nuvem). Premissa a validar:
   modelos assim preveem a resposta cerebral média de quem assiste, não o que o influenciador sente.
   Serve como sinal de engajamento do trecho, não de qualidade do prato.
4. Scraping de Instagram/TikTok viola os termos das plataformas. Preferir API oficial ou dados dos criadores.
5. Comentários podem ser inflados por sorteios e fãs: por isso o filtro de spam e o Wilson.
6. Valor real do produto: curadoria + ranking transparente.

## 4. Fontes de dados: o que foi tentado
- **Apify (token):** formulário seguro recusado pelo usuário. Conector do Apify existe no registro mas não está instalado.
- **Sprout Social:** não há conector na sessão na nuvem. O login está no Chrome do computador do usuário.
  Sprout Social (social) só mostra perfis conectados à conta; o Listening (se o plano tiver) acompanha
  hashtags/palavras-chave públicas. O link `influencer.sproutsocial.com/organization/integrations`
  é o produto de influenciadores e exige login: não foi aberto.
- **Chrome extension:** não funciona na sessão na nuvem (sem as ferramentas `mcp__claude-in-chrome__*`).
- **Computador do usuário** (`DREAMERS14093sumi-2`): pastas JARVIS, PROJECTS_SD, supergasbras bloqueadas
  por estarem em `~/Library`/`AppData`.
- Conclusão: a sessão na nuvem não muda de lugar. Para usar o Sprout, abrir uma **sessão nova no computador**.

## 5. Como rodar local
1. No computador, crie uma pasta comum (ex.: `~/Projetos/gastro`), fora de Library/AppData.
2. `git clone` do repo (ou `git pull`) e `git checkout claude/serene-thompson-lljz98`.
3. Entre na pasta do repo e rode o Claude Code ali, com o Chrome aberto e a extensão do Claude conectada
   (Sprout já logado).
4. `export ANTHROPIC_API_KEY=...` para o `extract.py`.

## 6. Prompt para colar na sessão local
> Leia `gastro/README.md`, `gastro/docs/METODOLOGIA.md` e `gastro/docs/HISTORICO.md`.
> No Sprout Social (já logado no Chrome), use a área de influenciadores e/ou o Listening: monte buscas
> com hashtags e palavras-chave de comida do Rio (#comidaderua, #restauranteRJ, #bar, #doceria, #cafe,
> "melhor X do Rio" etc.) e liste ~20 criadores de comida do Rio. Exporte posts e comentários em JSON
> para `gastro/pipeline/data/raw/` (fica fora do git). Ajuste os campos do `ingest_apify.py` ao formato
> exportado, rode `ingest_apify.py` e `extract.py` e mostre as 20 primeiras entidades extraídas
> (restaurante, prato, sentimento) para eu conferir à mão. Não colete dados facial/biométricos.

## 7. Próximos passos
1. Dados reais do piloto (20 criadores, Rio) via Sprout, Apify ou export manual.
2. Medir acerto da extração contra rotulagem manual (~200 posts).
3. Validar o score contra avaliação de curadores humanos.
4. Só depois testar emoção/TRIBE como feature, com consentimento, e ver se melhora a correlação.
5. Canal de contestação para restaurantes e transparência de curadoria.
