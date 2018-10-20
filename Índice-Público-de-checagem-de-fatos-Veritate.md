Um índice público com informações sobre as checagens de fatos indexadas para **consumo por sistemas**, que poderão consultá-lo através de uma _API REST_, com **informações apresentadas em JSON**.

É a partir desta API que alimentamos a busca Veritate e **terceiros poderão criar novos serviços, apps, etc com as informações do índice público**.  Por exemplo, um plugin de WordPress poderia apresentar links de checagem de fatos para palavras-chave usadas no post de um blog.

De fato, nós usamos este índice e a API para criar o [buscador](https://busca.veritate.ong.br/)

## Fazendo uma consulta

Na atual versão, baseada na [API REST do WordPress](https://developer.wordpress.org/rest-api/), basta fazer uma consulta à URL `https://veritatecrawler.wowperations.com.br/wp-json/wp/v2/posts`, que retorna uma resposta em JSON com um `array` (i.e. vetor, matriz) contendo um ou mais resultados como o abaixo:

```json
[
	{
		"id": 1988,
		"date": "2018-05-17T09:00:23",
		"date_gmt": "2018-05-17T12:00:23",
		"modified": "2018-05-17T09:00:23",
		"modified_gmt": "2018-05-17T12:00:23",
		"title": {
			"rendered": "O que disseram os presidenciáveis diante da Frente Nacional de Prefeitos?"
		},
		"featured_media": 1989,
		"categories": [
			3
		],
		"tags": [
			1335
		],
		"post_authors": "por Chico Marés, Nathália Afonso",
		"source_url": "http://piaui.folha.uol.com.br/lupa/2018/05/17/prefeitos-presidenciaveis/",
		"_links": {
			"self": [
				{
					"href": "https://veritatecrawler.wowperations.com.br/wp-json/wp/v2/posts/1988"
				}
			],
			"collection": [
				{
					"href": "https://veritatecrawler.wowperations.com.br/wp-json/wp/v2/posts"
				}
			]
		}
	}
]
```
Para saber mais sobre os campos retornado, limites de uso e outros detalhes da API, consulte a página usando [[API do Índice Público|Usando API do Índice Público]].