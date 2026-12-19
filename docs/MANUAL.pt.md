# Otimizador de Cortes SINDEN — Manual do usuário

**Idioma:** [English](./MANUAL.md) | [Español](./MANUAL.es.md) | **Português** | [Français](./MANUAL.fr.md) | [Deutsch](./MANUAL.de.md) | [Italiano](./MANUAL.it.md)

_Guia completo de cada tela, botão, caixa de seleção, aviso e configuração_

## Conteúdo

- [1. Área de trabalho e primeiros passos](#primeros-pasos) — Como a tela em 3 colunas é organizada, divisores ajustáveis, unidades e seu primeiro plano de corte.
- [2. Barra superior e menu principal](#barra-superior) — Cada botão do cabeçalho e todas as ações do menu de três pontos (⋮).
- [3. Tabelas de Peças e Chapas](#tablas-entradas) — Como digitar medidas, caixas de seleção, reordenação, colunas ocultas (+N) e menus de linha/tabela.
- [4. Painel de Opções de corte](#opciones-corte) — Espessura da serra (kerf) e todos os 6 interruptores do projeto.
- [5. Avisos, cores das linhas e validação](#avisos-y-colores) — O que significa cada cor, triângulo de alerta, ícone e aviso — antes e depois de calcular.
- [6. Plano de corte e cadeados de planos](#visor-y-candados) — Zoom, rolagem, Ver todas, rotação, paletas de cores e como travar planos favoritos antes de recalcular.
- [7. Resumo e Sequência guiada de cortes](#resumen-y-cortes) — Entendendo as métricas de aproveitamento, detalhamento das sobras e cortes em guilhotina passo a passo.
- [8. Janela de Configurações](#configuracion) — Referência detalhada das abas Geral, Otimização e Desempenho.
- [9. Importar, Exportar e Etiquetas QR](#importar-exportar-etiquetas) — Importação de Excel/CSV, relatórios de oficina em PDF/PNG/SVG/Excel e impressão de etiquetas QR calibradas.
- [10. Atalhos de teclado, privacidade e atualizações](#atajos-y-soporte) — Todos os atalhos de teclado, garantia de trabalho 100% offline, registro de diagnóstico e atualizações.

---

<a id="primeros-pasos"></a>
## 1. Área de trabalho e primeiros passos

_Como a tela em 3 colunas é organizada, divisores ajustáveis, unidades e seu primeiro plano de corte._

O Otimizador de Cortes SINDEN calcula planos de corte 2D por guilhotina para materiais em chapas (madeira, MDF, MDP, compensado, acrílico, vidro, metal) 100% offline no seu computador. Todos os projetos são gravados internamente em milímetros (mm), mas você pode trabalhar livremente em milímetros (mm), centímetros (cm) ou polegadas (in).

> **Área de trabalho em três colunas com divisores ajustáveis** — Esquerda: Peças, Chapas e Opções de corte. Centro: Plano de corte interativo. Direita: Resumo e Sequência de cortes.

| Área | O que contém | Como ajustar |
| --- | --- | --- |
| Coluna esquerda (Entradas) | Painéis recolhíveis de Peças, Chapas e Opções. | Arraste o divisor vertical entre Esquerda e Centro. Clique duas vezes no divisor (ou pressione Enter com ele focado) para redefinir. |
| Coluna central (Diagrama) | Barra de ferramentas, chapas em escala, medidas, etiquetas, sobras e destaque do corte ativo. | Mantém sempre uma largura mínima visível para que o plano de corte nunca desapareça. |
| Coluna direita (Resultados) | Painéis recolhíveis de Resumo (abas Total / Configurações) e Sequência de cortes. | Arraste o divisor vertical entre Centro e Direita. As larguras das colunas são lembradas automaticamente. |

- Comece em 3 passos: (1) Informe as medidas das suas chapas em Chapas, (2) Informe as peças que precisa cortar em Peças, (3) Clique no botão verde Calcular na barra superior.
- Quer testar agora mesmo? Clique em Carregar exemplo no diagrama central vazio para abrir um caso de teste com 40 peças.
- Instalações novas abrem em inglês por padrão e em mm. Tanto o idioma quanto a unidade escolhida (mm, cm ou in) ficam salvos para a próxima vez que você abrir o programa.

> [!TIP]
> **Trabalhando em polegadas (in):** Quando polegadas estiverem selecionadas em Configurações, você pode digitar decimais (24.5 ou 0.125) ou frações (24 1/2, 24-1/2, 3/8, 5/16"). As frações são convertidas automaticamente ao sair da célula, e as áreas no Resumo passam para in² e ft².

---

<a id="barra-superior"></a>
## 2. Barra superior e menu principal

_Cada botão do cabeçalho e todas as ações do menu de três pontos (⋮)._

> **Disposição da barra superior** — Esquerda: Nome do projeto e ações principais. Direita: Desfazer/Refazer, Idioma, Tema, Configurações, Manual (?) e Menu principal (⋮).

### Botões da barra superior

| Botão / Controle | Descrição |
| --- | --- |
| **Calcular (verde)** | Executa o otimizador do zero usando todas as peças ativas, chapas ativas, opções e configurações. Se houver planos com cadeado, pede confirmação antes de remover os cadeados. |
| **Recalcular (N livres)** | Aparece apenas quando há pelo menos um plano travado com cadeado. Mantém intactos os planos com cadeado e reotimiza somente as peças restantes nos planos livres. |
| **Salvar / Salvar como…** (`Ctrl+S / Ctrl+Shift+S`) | Salva o arquivo de projeto .json aberto (peças, chapas, opções de corte, configurações de otimização e último cálculo). Um pequeno ponto ao lado do nome indica alterações não salvas. Clique na seta para Salvar como… |
| **Desfazer** (`Ctrl+Z`) | Reverte a última alteração do projeto (até 100 passos), incluindo edições de células, reordenação de linhas, importações, limpeza de tabelas e Novo projeto em branco. |
| **Refazer** (`Ctrl+Y / Ctrl+Shift+Z`) | Reaplica uma alteração que acabou de ser desfeita. |
| **Idioma (EN / ES / PT)** | Alterna instantaneamente toda a interface, os textos do diagrama, as exportações e este manual entre os idiomas disponíveis. |
| **Tema (Claro / Escuro / Windows)** | Alterna entre modo Claro, modo Escuro ou seguir automaticamente a aparência do Windows. |
| **Configurações (engrenagem)** | Abre a janela de Configurações (Unidades, ordem das medidas, decimais, regras de otimização, disposição das peças, refile e núcleos da CPU). |
| **Manual do usuário (?)** (`F1`) | Abre este manual integrado offline a qualquer momento. |
| **Menu principal (⋮)** | Abre as opções de arquivo, importar/exportar, etiquetas, diagnóstico, atualizações e apoio. |

| Opção do menu (⋮) | Para que serve |
| --- | --- |
| Novo projeto em branco | Limpa o projeto atual para começar do zero. Pede confirmação se houver alterações não salvas e ainda pode ser desfeito com Ctrl+Z. |
| Abrir projeto (Ctrl+O) | Abre um arquivo .json salvo do SINDEN, restaurando peças, chapas, opções, configurações de otimização e último resultado salvo (reinicia o histórico de desfazer). |
| Importar… | Abre o importador de Excel (.xlsx), CSV/TSV ou colagem direta do Excel para Peças ou Chapas. |
| Exportar… | Abre a janela de Exportação para salvar relatórios em PDF, imagens PNG, gráficos vetoriais SVG ou planilhas Excel (.xlsx). |
| Imprimir etiquetas das peças | Abre o gerador de etiquetas adesivas com QR (folhas em PDF + página de teste de calibração em 100%). |
| Manual do usuário (F1) | Abre este manual integrado. |
| Relatar um problema | Exporta um arquivo de texto local de diagnóstico (últimas ações e erros técnicos) para ajudar a investigar falhas. Nada é enviado automaticamente pela internet. |
| Sobre | Mostra a versão instalada, informações de licença e o botão Verificar atualizações (só acessa o GitHub quando você clica). |
| ♥ Apoiar o projeto | Abre uma janela breve de agradecimento com link para doação voluntária via PayPal (abre no seu navegador). A cada 100 aberturas do programa, um lembrete discreto convida você a apoiar o desenvolvimento sem interromper seu trabalho. |

---

<a id="tablas-entradas"></a>
## 3. Tabelas de Peças e Chapas

_Como digitar medidas, caixas de seleção, reordenação, colunas ocultas (+N) e menus de linha/tabela._

Tanto Peças quanto Chapas funcionam como tabelas rápidas no estilo planilha. Pressione Enter para avançar entre as células com agilidade; ao pressionar Enter na última linha, uma nova linha é criada automaticamente. O contador no cabeçalho de cada painel mostra o total de unidades ativas (soma das quantidades de linhas marcadas e válidas).

| Coluna / Controle | Onde aparece | Função |
| --- | --- | --- |
| Caixa do cabeçalho | Peças e Chapas | Marca ou desmarca todas as linhas da tabela de uma vez. |
| Caixa de cada linha | Peças e Chapas | Inclui (marcada) ou exclui temporariamente (desmarcada) essa linha do cálculo sem apagá-la. Linhas desmarcadas nunca exibem cores de resultado. |
| Comp. / Larg. | Peças e Chapas | Medidas na unidade ativa (mm, cm ou in). A ordem pode ser invertida para Largura × Comprimento em Configurações. Aceita ponto ou vírgula decimal e frações em polegadas. |
| Qtd. (Quantidade) | Peças e Chapas | Número inteiro (mínimo 1). Passe o mouse ou foque o campo para ver as setas de aumentar/diminuir, ou use as setas ↑ / ↓ do teclado. A roda do mouse é bloqueada para evitar alterações acidentais ao rolar. |
| Prio. (Prioridade) | Somente Peças (quando ativa) | Número inteiro de 1 a 99, onde 1 é a prioridade MAIS ALTA (entra primeiro nas primeiras chapas). Usa as mesmas setas ↑ / ↓. |
| Etiqueta | Somente Peças (quando ativa) | Nome personalizado (ex.: Lateral esq., Porta A) exibido no diagrama, na sequência de cortes, nas exportações e nas etiquetas QR. |
| Material | Peças e Chapas (quando ativa) | Nome do material com preenchimento automático dos materiais já usados no projeto. As peças são colocadas APENAS em chapas com exatamente o mesmo material. |
| Bordas | Somente Peças (quando ativa) | Seletor de fita de borda nos 4 lados (Superior, Direita, Inferior, Esquerda). Desenhado como traços grossos no diagrama, nos PDFs e nas etiquetas QR. |
| Veio | Somente Peças (quando ativa) | Controla se a peça pode girar 90°: Livre (pode girar), No comprimento (veio horizontal) ou Na largura (veio vertical). |

### Botões de ação da tabela e da linha

| Botão / Controle | Descrição |
| --- | --- |
| **Adicionar linha (+)** | Adiciona uma nova linha em branco ao final de Peças ou Chapas. |
| **Importação rápida** | Abre a janela Importar já apontando diretamente para essa tabela (Peças ou Chapas). |
| **Limpar tabela (lixeira)** | Remove todas as linhas da tabela após uma janela de confirmação informando quantas linhas serão excluídas. Ainda pode ser desfeito com Ctrl+Z. |
| **Alça de arraste** | Arraste na vertical para reordenar linhas. Também é possível usar Mover para cima / Mover para baixo no menu da linha. |
| **Duplicar linha** | Cria uma cópia exata da linha logo abaixo (dentro do menu ⋮ da linha). |
| **Inverter Comp. ↔ Larg.** | Troca Comprimento e Largura daquela linha com um clique (dentro do menu ⋮ da linha). |

> [!NOTE]
> **Colunas ocultas (indicador +N) quando a coluna esquerda está estreita:** Cada linha permanece sempre limpa em uma única linha. Se você estreitar a coluna esquerda com opções extras ativas, as colunas se ocultam nesta ordem: Veio → Bordas → Etiqueta → Material → Prioridade (caixa de seleção, Comp., Larg. e Qtd. nunca se ocultam). Um selo +N aparece no cabeçalho e um pequeno ponto aparece em cada linha (destacado quando algum campo oculto tem valor). Clique no ponto ou no menu ⋮ da linha para editar campos ocultos sem alargar o painel.

---

<a id="opciones-corte"></a>
## 4. Painel de Opções de corte

_Espessura da serra (kerf) e todos os 6 interruptores do projeto._

O painel Opções, na parte inferior da coluna esquerda, controla as regras de corte que ficam salvas dentro de cada arquivo de projeto.

> **Fita de borda (4 lados) e Direção do veio** — Bordas indicam quais lados recebem fita de borda; Veio trava a orientação da peça conforme o sentido do veio da chapa.

| Opção | Padrão | O que faz |
| --- | --- | --- |
| Espessura da serra (kerf) | 0 mm | Espessura consumida pelo disco da serra em cada corte (ex.: 3 mm ou 1/8 in). Salva em mm e convertida para sua unidade ativa. |
| Caber em uma chapa | Desligado | Restringe a otimização a no máximo 1 chapa no total. Peças que não couberem nessa única chapa são listadas como não colocadas. |
| Etiquetas das peças | Desligado | Exibe a coluna Etiqueta em Peças para nomear cada peça e ver esse nome nos diagramas, exportações e etiquetas QR. |
| Materiais | Desligado | Exibe a coluna Material em Peças e Chapas. Cada material é otimizado separadamente e aparece no título de cada chapa. |
| Fita de borda | Desligado | Exibe o seletor de 4 bordas em Peças para marcar os lados com fita de borda no diagrama, nos PDFs e nas etiquetas. |
| Direção do veio | Desligado | Exibe o seletor de Veio em Peças (Livre / No comprimento / Na largura). Peças com veio fixo não são giradas contra o sentido da chapa. |
| Prioridade por peça | Desligado | Exibe a coluna Prio. (1 = mais alta, 99 = mais baixa). Desligado, todas as peças têm a mesma prioridade e o motor principal mais rápido (PackingSolver) é usado. Ligado com prioridades diferentes, posiciona primeiro a prioridade 1 e preenche os espaços restantes. |

> [!WARNING]
> **Convenção de prioridade (1 = primeiro):** Números menores têm prioridade MAIOR: peças de prioridade 1 entram primeiro nas primeiras chapas, depois 2, 3 e assim por diante. Deixe Prioridade por peça DESLIGADA se não precisar forçar uma ordem específica, pois com prioridade igual o motor principal obtém o melhor aproveitamento de chapa.

---

<a id="avisos-y-colores"></a>
## 5. Avisos, cores das linhas e validação

_O que significa cada cor, triângulo de alerta, ícone e aviso — antes e depois de calcular._

> **Estados visuais das linhas na tabela Peças** — Aviso prévio ao cálculo (borda tracejada) comparado aos resultados após calcular (verde, âmbar, vermelho ou sem cor se desativada).

### Ícones e estados de linha explicados

| Botão / Controle | Descrição |
| --- | --- |
| **Aviso prévio ao cálculo (borda tracejada + triângulo amarelo)** | Aparece em tempo real ANTES de clicar em Calcular sempre que uma peça ativa tem um problema evidente: medida vazia ou zero, nenhuma chapa ativa desse material, ou a peça não cabe na área útil de nenhuma chapa (considerando rotação, veio e refile). Passe o mouse para ler o motivo exato. Ainda permite clicar em Calcular. |
| **Linha verde (todas colocadas, ex.: 4/4)** | Todas as unidades solicitadas dessa peça foram encaixadas no cálculo atual. |
| **Linha âmbar (colocação parcial, ex.: 2/4)** | Algumas unidades couberam e outras ficaram de fora. Passe o mouse ou leia a nota na linha para ver o motivo. |
| **Linha vermelha (nenhuma colocada, ex.: 0/4)** | Nenhuma unidade dessa peça pôde ser colocada. Passe o mouse ou clique no aviso do Resumo para ver o motivo. |
| **Barra de progresso e botão Cancelar** | Exibida abaixo da barra superior durante a otimização. Mostra o progresso real (%) e os núcleos da CPU em uso. Clicar em Cancelar interrompe o cálculo com segurança sem perder o último resultado válido. |

| Motivo da peça não colocada | O que causou | Como resolver |
| --- | --- | --- |
| Maior do que a chapa | A peça ultrapassa a área útil de todas as chapas ativas (após descontar o refile superior/inferior/esquerdo/direito e respeitar o veio). | Adicione uma chapa maior, reduza o refile em Configurações ou permita girar a peça (Veio = Livre). |
| Sem chapa deste material | Materiais está ligado e nenhuma chapa ativa possui exatamente o mesmo nome de material. | Adicione uma chapa ativa com esse material ou corrija diferenças de digitação. |
| Não cabe em uma chapa | Caber em uma chapa está ativado e acabou o espaço nessa única chapa. | Desative Caber em uma chapa em Opções ou reduza a quantidade de peças. |
| Não restam chapas disponíveis | Todas as chapas em estoque cadastradas na tabela Chapas foram usadas. | Aumente a quantidade (Qtd.) de chapas na tabela Chapas. |

> [!NOTE]
> **Por que as cores somem assim que você edita:** Sempre que você altera qualquer peça, chapa, opção ou regra de otimização, as cores verde/âmbar/vermelho desaparecem imediatamente e o Diagrama/Resumo exibem o aviso de que as entradas mudaram. Assim você nunca confunde um resultado antigo com seus novos dados. Clique em Calcular para atualizar.

Dica: quando o painel Resumo mostrar o alerta "N peças não foram colocadas", clique em qualquer peça dessa lista para expandir automaticamente o painel Peças (caso esteja recolhido), rolar direto até a linha dela e destacá-la.

---

<a id="visor-y-candados"></a>
## 6. Plano de corte e cadeados de planos

_Zoom, rolagem, Ver todas, rotação, paletas de cores e como travar planos favoritos antes de recalcular._

### Controles da barra do diagrama

| Botão / Controle | Descrição |
| --- | --- |
| **Travar / Destravar visualização** | Congela o zoom e o arraste na tela para que cliques ou a roda do mouse não movam a visualização por acidente. NÃO trava planos de corte durante o cálculo (use o cadeado da chapa para isso). |
| **Redefinir visualização** | Restaura o zoom padrão e centraliza o diagrama da chapa. |
| **Ver todas** | Mostra todos os planos de corte distintos de uma vez em uma grade rolável. Clique em qualquer cartão de chapa ou use as setas para focar um único plano. |
| **Ajustar largura** | Escala o diagrama para que as chapas preencham toda a largura disponível da janela. |
| **Aproximar (+) / Afastar (−)** | Ajusta a ampliação. Você também pode usar Ctrl + roda do mouse para dar zoom na posição do cursor, ou só a roda do mouse para rolar entre os planos. |
| **Tamanho do texto (+ / −)** | Aumenta ou diminui o tamanho da fonte das medidas e etiquetas dentro do diagrama. |
| **Paleta de cores** | Alterna entre as paletas de cores integradas para as peças (adaptadas aos modos claro e escuro). |
| **Mostrar / Ocultar medidas** | Liga ou desliga as medidas das peças e as cotas externas em vermelho no diagrama. |
| **Mostrar / Ocultar etiquetas** | Liga ou desliga as etiquetas das peças no diagrama (útil quando há muitas peças pequenas juntas). |
| **Girar visualização 90°** | Gira a chapa exibida entre horizontal e vertical. Todas as medidas, etiquetas e textos de sobra permanecem na horizontal e fáceis de ler. |
| **Exportação rápida** | Atalho direto para abrir a janela Exportar (PDF, PNG, SVG, Excel). |
| **Etiquetas rápidas** | Atalho direto para abrir a janela de Etiquetas QR das peças. |

> **Travando planos com cadeados e recalculando os livres** — Os planos com cadeado ficam fixos; Recalcular reotimiza somente as peças restantes nos planos destravados.

### Cadeados de planos (protegendo planos que você aprovou)

| Botão / Controle | Descrição |
| --- | --- |
| **Plano livre** | Clique no ícone de cadeado em qualquer cartão de plano para congelar exatamente aquela disposição. |
| **Plano com cadeado** | Protegido contra alterações. Ao clicar em Recalcular (N livres) na barra superior, os planos com cadeado ficam intactos e apenas as peças restantes são reotimizadas. |

> [!NOTE]
> **Planos iguais (selo ×N) e aviso de economia sem cadeados:** Quando Agrupar chapas iguais está ativo, chapas com o mesmo plano de corte são agrupadas em um único cartão com o selo ×N (ex.: ×3 significa cortar esse plano exatamente 3 vezes). Após usar Recalcular com cadeados, o SINDEN compara o resultado em segundo plano com uma otimização totalmente livre: se remover os cadeados puder economizar chapas ou bastante material, um aviso aparece no topo para você decidir se mantém os cadeados ou clica em Calcular do zero.

---

<a id="resumen-y-cortes"></a>
## 7. Resumo e Sequência guiada de cortes

_Entendendo as métricas de aproveitamento, detalhamento das sobras e cortes em guilhotina passo a passo._

A coluna direita reúne dois painéis recolhíveis: Resumo (com as abas Total e Configurações) e Sequência de cortes.

| Métrica do Resumo | Significado |
| --- | --- |
| Barra e selo de aproveitamento (%) | Percentual da área total das chapas transformado em peças úteis em relação às sobras/desperdício. |
| Chapas usadas | Quantidade total de chapas físicas necessárias (incluindo repetições ×N). |
| Área das peças | Área total de todas as peças colocadas em mm², cm² ou in². Passe o mouse para ver o equivalente em m² (ou ft² em polegadas). |
| Área de sobras / desperdício | Área total da chapa não ocupada por peças, detalhada abaixo em Sobras aproveitáveis (acima da medida mínima), Retalhos estreitos (desperdício) e Serra e refile. |
| Total de cortes e Comprimento de corte | Número de cortes de guilhotina na serra e distância linear total percorrida pelo disco. |
| Peças cortadas | Peças colocadas em relação ao total pedido (ex.: 40 / 40). |
| Sobras geradas | Quantidade de retângulos de sobra gerados em todas as chapas. |

> **Sequência guiada de cortes passo a passo** — Selecionar qualquer linha de corte — ou clicar em Iniciar — destaca a linha tracejada #N diretamente no diagrama.

- Cada linha em Sequência de cortes mostra: # (número do passo), Peça (medidas do que está sendo cortado), Corte (eixo e posição exata a partir da borda) e Resultado (peça ou sobra obtida).
- Clique em qualquer linha da tabela para destacar essa linha de corte exata no diagrama central com o selo #N.
- Clique em Iniciar para entrar no modo guiado passo a passo: um cartão compacto exibe o corte ativo com botões Anterior, Próximo e Parar, avançando automaticamente para a próxima chapa ao concluir a atual.
- A aba Configurações dentro do Resumo mostra um resumo somente leitura da unidade, espessura da serra, disposição das peças e regras aplicadas para conferência rápida.

---

<a id="configuracion"></a>
## 8. Janela de Configurações

_Referência detalhada das abas Geral, Otimização e Desempenho._

| Aba | Configuração | Opções e efeito |
| --- | --- | --- |
| Geral | Unidade de exibição e entrada | Milímetros (mm), Centímetros (cm) ou Polegadas (in). O armazenamento interno é sempre exato em mm. A unidade escolhida é lembrada ao reabrir o app. Em polegadas, decimais e frações (24 1/2, 3/8) são aceitos. |
| Geral | Ordem das medidas | Comprimento × Largura ou Largura × Comprimento. Atualiza cabeçalhos das tabelas, textos do diagrama e exportações. |
| Geral | Casas decimais visíveis | 0, 1, 2 ou 3 casas decimais para exibir medidas e áreas calculadas (os campos editáveis preservam até 4 decimais para nunca truncar o que você digita). |
| Geral | Idioma | Altera imediatamente o idioma da interface e do manual (inglês por padrão em instalações novas; extensível para novos idiomas). |
| Geral | Aparência (Tema) | Claro, Escuro ou Seguir o tema do Windows. |
| Otimização | Agrupar chapas iguais | Automático (agrupa planos idênticos com ×N), Sim ou Não (exibe cada chapa separadamente). |
| Otimização | Prioridade de otimização | Menor desperdício (prioriza menos chapas e sobras maiores aproveitáveis) ou Menos cortes (prioriza árvores de corte mais simples com menos passadas na serra). |
| Otimização | Disposição das peças | Automático (deixa o maior retalho possível, no lado que for), Encostar no lado comprido (deixa uma faixa longa de sobra no lado comprido oposto) ou Encostar no lado curto (deixa um bloco retangular grande no lado curto oposto). |
| Otimização | Medida mínima de sobra | Menor lado que uma sobra deve ter para contar como sobra aproveitável e não como retalho estreito (desperdício). |
| Otimização | Refile de bordas (Superior / Inferior / Esquerdo / Direito) | Margem refilada de cada borda das chapas brutas antes de cortar as peças (útil para bordas de fábrica lascadas ou irregulares). Descontado automaticamente da área útil. |
| Desempenho | Núcleos da CPU | Número de threads paralelas usadas durante a otimização (padrão: metade dos núcleos disponíveis). Mais núcleos testam várias ordens de peças ao mesmo tempo em projetos maiores. |

> **Modos de Disposição das peças (lados físicos da chapa)** — Lado comprido e Lado curto sempre se referem às bordas físicas da chapa, mesmo que você gire a visualização do diagrama.

> [!TIP]
> **A Disposição das peças nunca gasta chapas extras:** Nos três modos (Automático, lado comprido e lado curto) o programa calcula primeiro a quantidade de chapas e depois reorganiza apenas a chapa com mais sobra de cada material (e suas cópias idênticas ×N); mudar de modo não muda a quantidade de chapas. O Automático fica com o maior retalho; com a prioridade de menos cortes, os cortes vêm primeiro.

Use Restaurar padrões no canto inferior esquerdo de Configurações para voltar todos os ajustes aos valores de fábrica.

---

<a id="importar-exportar-etiquetas"></a>
## 9. Importar, Exportar e Etiquetas QR

_Importação de Excel/CSV, relatórios de oficina em PDF/PNG/SVG/Excel e impressão de etiquetas QR calibradas._

### Formatos suportados

| Botão / Controle | Descrição |
| --- | --- |
| **Importar (Excel .xlsx, CSV/TSV ou Colar)** | Escolha o destino (Peças ou Chapas) e a unidade de origem (mm, cm ou in). Arraste um arquivo ou cole células direto do Excel. As colunas são detectadas automaticamente e podem ser ajustadas na pré-visualização. |
| **Exportar relatório PDF** | PDF vetorial pronto para imprimir: cabeçalho personalizável, logotipo opcional (PNG/JPG), página de Resumo opcional, 1 / 2 / 4 / 6 chapas por página, orientação (Automática / Paisagem / Retrato), desenho no topo ou centralizado, tamanho da fonte, tabelas de corte, data e numeração. |
| **Exportar imagem PNG** | Imagem nítida em fundo branco do plano ativo ou de todos os planos em resolução Normal (1600 px) ou Alta (2400 px). |
| **Exportar vetor SVG** | Diagrama vetorial escalável do plano ativo ou de todos os planos para CAD, editores vetoriais ou impressões nítidas em qualquer tamanho. |
| **Exportar Excel (.xlsx)** | Planilha formatada com até 3 abas selecionáveis: Resumo geral, Peças e chapas, e Sequência numerada de cortes com sobras. |
| **Imprimir etiquetas das peças (PDF com QR)** | Gera uma etiqueta adesiva para cada peça cortada com código QR vetorial nítido, medidas, número da chapa, material, esquema de fita de borda e ordem de serviço opcional. |
| **Página de teste de calibração (100%)** | Disponível mesmo antes de calcular. Imprime a grade de etiquetas com marcas de alinhamento nos cantos e réguas exatas de conferência de 100 mm × 50 mm. |

> [!NOTE]
> **Importando em uma tabela já preenchida: Unir ou Substituir:** Se a tabela de destino já tiver linhas, clicar em Importar pergunta se você deseja Unir (adicionar as novas linhas no final), Substituir (apagar as existentes e manter só as importadas) ou Cancelar. Colunas extras detectadas (Etiquetas, Materiais, Fita de borda, Veio, Prioridade) são ativadas automaticamente e toda a importação pode ser desfeita de uma vez com Ctrl+Z.

> **Calibrando folhas de etiquetas adesivas com a Página de teste (100%)** — Imprima em escala 100% (Tamanho real), sobreponha a página de teste à sua folha adesiva contra a luz e ajuste o deslocamento X/Y em passos de 0,5 mm.

- Os modelos prontos incluem 7 formatos padrão A4 e Carta tipo Avery (3×7, 3×8, 2×7, 2×4, 3×10, 2×5 e Carta 3×7) além de uma grade totalmente Personalizada.
- Clique em qualquer célula do esquema da primeira folha para começar a imprimir na etiqueta #N (reaproveitando folhas parcialmente usadas sem desperdício).
- Escolha a ordenação das etiquetas: Chapa por chapa, Por peça, Por material ou Por tamanho.
- Seu ajuste de alinhamento X/Y da impressora (em mm, aceita valores negativos) fica salvo automaticamente no computador.

---

<a id="atajos-y-soporte"></a>
## 10. Atalhos de teclado, privacidade e atualizações

_Todos os atalhos de teclado, garantia de trabalho 100% offline, registro de diagnóstico e atualizações._

| Atalho | Ação |
| --- | --- |
| F1 | Abrir ou fechar este Manual do usuário. |
| Ctrl + S | Salvar o projeto atual (ou abrir Salvar como… se for novo). |
| Ctrl + Shift + S | Salvar o projeto como um novo arquivo .json. |
| Ctrl + O | Abrir um arquivo de projeto .json existente. |
| Ctrl + Z | Desfazer a última edição do projeto (até 100 passos). |
| Ctrl + Y  ou  Ctrl + Shift + Z | Refazer uma edição desfeita. |
| Ctrl + Roda do mouse | Aproximar ou afastar o plano de corte centralizado no cursor. |
| Roda do mouse (diagrama) | Rolar suavemente entre os planos de corte. |
| Enter (dentro das tabelas) | Ir para a próxima célula; na última linha, adicionar uma nova linha. |
| Setas ↑ / ↓ (Qtd. / Prio.) | Aumentar ou diminuir o valor inteiro de 1 em 1. |
| Escape | Fechar qualquer janela modal ou menu suspenso aberto. |

> [!NOTE]
> **100% offline e privacidade:** Todos os cálculos de corte, importações, exportações em PDF/Excel e geração de etiquetas QR acontecem localmente no seu PC. Nada é enviado para a nuvem. O aplicativo só acessa a internet quando você clica explicitamente em Verificar atualizações (em Sobre) ou Doar via PayPal (que abre o seu navegador).

| Ferramenta de suporte | Localização | O que você precisa saber |
| --- | --- | --- |
| Exportar registro de diagnóstico | Menu principal (⋮) → Relatar um problema | Salva um arquivo de texto no seu PC com ações recentes da interface e erros técnicos. Omite etiquetas das peças e nomes de projeto, mas inclui medidas de cálculos recentes — revise antes de compartilhar. |
| Verificar atualizações | Menu principal (⋮) → Sobre | Consulta a página pública oficial de Releases no GitHub em busca de um instalador Windows assinado mais recente. Sempre salve seu projeto antes de instalar uma atualização. |
| Apoio voluntário | Menu principal (⋮) → ♥ Apoiar o projeto | O Otimizador de Cortes SINDEN é gratuito e continuará gratuito. Doações são estritamente voluntárias via PayPal no seu navegador. |
