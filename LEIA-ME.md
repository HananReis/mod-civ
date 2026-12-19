# UNICIV — Evolution of Civilizations

## Versão 0.4.5

Conjunto de regras base para Unciv 5.0.7. Inclui 22 eras, 432 pesquisas, 200 recursos, 173 construções, 56 civilizações jogáveis, seis novas ramificações de políticas, 12 melhorias territoriais próprias e recursos estratégicos para cadeias de materiais. Materiais consumidos por edifícios e melhorias estão marcados como recursos armazenáveis. A base Gods & Kings fornece os demais objetos e as regras nativas.

## Instalação

Baixe este repositório como ZIP pelo GitHub e extraia a pasta baixada. Ela deve conter diretamente `jsons`, `Images`, `game.atlas` e `game.png`. Copie essa pasta para a pasta `mods` do Unciv. No jogo, selecione o conjunto de regras base ao criar uma partida nova. No Android, a localização da pasta depende da versão e das permissões de armazenamento do aplicativo. Os arquivos do atlas já estão incluídos.

## Atualizações pelo gerenciador do Unciv

Para o repositório aparecer na lista de mods do Unciv, adicione estes tópicos na seção **About → Topics** do GitHub: `unciv-mod` e `unciv-mod-rulesets`. Depois, instale o mod pelo gerenciador do jogo, usando a busca ou a URL `https://github.com/HananReis/mod-civ`; uma cópia instalada manualmente por ZIP pode precisar ser reinstalada dessa forma para o jogo associá-la ao repositório. Quando houver uma nova versão, atualize a lista de mods e use a opção de atualização no gerenciador.

## Português do Brasil

O mod inclui traduções para o conteúdo próprio em `jsons/translations/Brazilian_Portuguese.properties`. Selecione **Português (Brasil)** nas configurações de idioma do Unciv. Os nomes e textos do jogo base usam a tradução fornecida pelo próprio Unciv.

## Recursos e materiais

Novas culturas (arroz, milho, batata e mandioca), cultivos de luxo (chá, café e cacau), borracha, madeira, argila, pedra de construção e calcário aparecem nas regiões apropriadas. Agronomia amplia o acesso às culturas e as melhorias de arrozais, rotação de culturas e agrofloresta oferecem novas escolhas agrícolas.

Madeira, pedra, tijolos, cimento e aço sustentam uma cadeia de melhorias e edifícios residenciais. Os edifícios consomem os materiais indicados quando a produção começa; olarias, cimenteiras e fundições transformam recursos extraídos em materiais de construção. O Unciv não tem um limite de moradia configurável por mods: estas construções representam a evolução da infraestrutura urbana com efeitos de jogo nativos, não um novo sistema de capacidade populacional.

Nesta versão foram adicionados 150 recursos inéditos, chegando a 200 recursos. A expansão cobre alimentos ancestrais e resilientes, especiarias, fibras, madeira, materiais cerâmicos e de construção, metais, minerais energéticos e recursos industriais. Os recursos estão vinculados a tecnologias da árvore principal e das novas ramificações.

As novas pesquisas dobram a árvore original, passando de 216 para 432 tecnologias distribuídas pelas 22 eras. As ramificações ampliam bem-estar, felicidade, guerra, agronomia, sobrevivência, política, segurança, artes, logística, ferramentas, direito, educação, reflorestamento, futurismo, inteligência artificial, engenharia Android, facções Android, cultura, religião, espaço, astronomia, medicina, biologia, química, física, economia, comércio, mineração e construção.

As 216 pesquisas adicionadas foram integradas às colunas históricas corretas, em vez de ficarem após a Era Pós-Humana. A árvore contém ramos conectados, com pré-requisitos entre tecnologias de cada período; as eras Digital e futuras também incluem caminhos de computação, biotecnologia, cibernética, Androids, espaço, exploração interestelar e tecnologias pós-humanas. A estrutura foi verificada para garantir que os pré-requisitos existam e não formem ciclos.

Agora todas as 432 pesquisas têm um resultado de jogo: tecnologias que já liberam unidades, construções, melhorias ou recursos mantêm esses efeitos; pesquisas sem um desbloqueio ou efeito próprio concedem um bônus único de Ciência, Cultura ou Ouro ao serem concluídas. O valor aumenta conforme o custo tecnológico, com limite para evitar desequilíbrio.

No início padrão, na Era Ancestral, cada civilização começa com um Colonizador e sem unidade militar gratuita. As configurações de início das eras posteriores permanecem inalteradas.

A progressão tecnológica agora tem uma única raiz inicial e marcos entre as eras: os ramos de uma era precisam ser concluídos para liberar a passagem à próxima, e **Future Tech** só fica disponível depois de todas as outras 431 pesquisas. A tecnologia Globalization foi reposicionada na Era Digital para corrigir uma ligação que apontava para uma coluna posterior.

Limitação do Unciv: o painel de pesquisas continua mostrando os nomes das tecnologias futuras, embora não permita pesquisá-las antes dos pré-requisitos. O formato de mod não oferece uma opção de criação de mundo para ocultar/revelar esses nós; adicionar esse modo de mistério exige uma mudança no código-fonte do jogo.

## Produção automática das cidades

Se uma cidade controlada pelo jogador começar automaticamente a produzir um trabalhador ao ficar sem construções disponíveis, desative **Auto-assign city production** em **Opções → Automação**. Essa escolha é uma configuração do Unciv, não do mod. Cidades-marionete continuam escolhendo a própria produção segundo as regras do jogo; para controlar sua fila, é necessário anexá-las quando essa opção estiver disponível.

## Civilizações jogáveis

O conjunto agora oferece 56 civilizações jogáveis — 22 adicionadas ao elenco anterior de 34 — além de 47 cidades-estado. As novas opções ampliam a representação da Suméria, Assíria, Fenícia, Hititas, Núbia, Axum, Gana, Mali, Congo, Khmer, Đại Việt, Majapahit, Tibete, Chola, Portugal, Polônia, Hungria, Brasil, Mapuche, Muisca, Zapotecas e Canadá. Cada uma tem líder, personalidade de IA existente, cidades, cores e habilidades compatíveis com o motor. É uma seleção histórica ampliada, não uma lista literal de todos os povos e Estados que já existiram.

## Bandidos, refugiados e peregrinos

Esta versão adiciona unidades próprias de bandidos, arqueiros, saqueadores, refugiados e peregrinos. Também adiciona acampamentos visivelmente separados para cada grupo. Todos continuam vinculados à civilização nativa dos bárbaros do Unciv; o motor atual não associa acampamentos diferentes a novas civilizações, cidades-estado ou países, nem permite evolução dinâmica para o mod em JSON.

As unidades podem aparecer no sistema nativo de acampamentos e combatem como unidades bárbaras. Os acampamentos alternam entre modelos de bandidos, refugiados e peregrinos, mas o tipo de acampamento não determina atualmente o grupo que cada unidade pertence. Ruínas também podem oferecer encontros de refugiados, peregrinos e bandidos.

## Validação

O comando mod-ci do Unciv 5.0.7 terminou com código 0 após verificar esta versão, sem erros ou avisos de conteúdo. O ambiente isolado ainda informa ausência de imagens de tutoriais do jogo base e emite avisos de inicialização gráfica que não são erros do mod. Uma partida foi iniciada com sucesso no desktop em versão anterior; não foi realizado teste em aparelho Android, partida completa, teste prolongado de IA ou salvamento e recarga.

## Escopo atual

As eras avançam por pesquisas. A árvore contém caminhos paralelos e pré-requisitos. Algumas pesquisas servem como pontos de acesso a construções futuras. As políticas usam efeitos nativos e podem coexistir. Os novos ícones são símbolos geométricos originais, com paletas por período.

Ainda faltam exclusão e transição entre ideologias, revoluções com criação dinâmica de civilizações, secessão, cismas, territórios sagrados, evolução autônoma de povos, clima e biomas dinâmicos, recuperação ambiental persistente, simulação espacial territorial e IA específica para esses sistemas. Os efeitos de combate e contaminação permanecem os do motor original. Não há implementação de alterações Kotlin nesta versão. A economia e o balanceamento precisam de testes de partidas longas.

## Arquitetura

O diretório jsons contém um Base Ruleset completo derivado dos dados oficiais. Techs.json organiza colunas e pré-requisitos, Eras.json define as eras, Buildings.json e TileImprovements.json definem conteúdo desbloqueável, Policies.json e Beliefs.json usam efeitos reconhecidos pelo motor. Images contém os ícones originais e game.atlas/game.png são os recursos empacotados para leitura no Android.

Para implementar a próxima etapa no motor, examine core/src/com/unciv/logic para o estado da partida e processamento de turnos, models/ruleset para definições, e logic/civilization para estado e decisões das civilizações. Sistemas persistentes precisam de serialização, migração de saves, testes de IA e orçamento de processamento. A localização exata de cada alteração deve ser confirmada na versão do código usada.

## Origem

Dados base e código do Unciv usados como referência vêm de https://github.com/yairm210/Unciv no commit bf3fe836a37b93eefd6cf4ef1f556da486b7a66e. A licença MPL 2.0 acompanha o mod. Os ícones adicionados foram desenhados por código para este projeto. Documentação oficial em https://yairm210.github.io/Unciv/Modders/Mods/ e https://yairm210.github.io/Unciv/Modders/Images-and-Audio/.
