# RADOME — Registro de decisões de arquitetura

## ADR-001 — Fonte técnica autoritativa

- **Data:** 8 de agosto de 2026
- **Estado:** aceita
- **Decisão:** `projetov1.tex`, seus capítulos incluídos e a bibliografia associada formam o documento técnico autoritativo.
- **Consequência:** documentos anteriores permanecem como histórico e não prevalecem em caso de conflito.
- **Histórico principal:** `Radome2.pdf`, `RadomeBrasil.pdf`, `RADOME V3.md`, `RADOME V3 — Arquitetura Eletrônica Distribuída Revisada.md`, `Projeto_Radomes_Multifaixa_Revisado.md`, `projeto_tecnico_radome_consolidado.md` e seus PDFs derivados.

## ADR-002 — Versionamento independente

- **Data:** 8 de agosto de 2026
- **Estado:** aceita
- **Decisão:** usar dois identificadores independentes: versão do documento e revisão da arquitetura.
- **Baseline atual:** documento 1.1; arquitetura 3, conceitual.
- **Consequência:** “RADOME V1” deixa de ser usado como identificador ambíguo do sistema completo. Uma nova compilação editorial pode alterar a versão documental sem alterar a arquitetura, e vice-versa.

## ADR-003 — Registro central de parâmetros

- **Data:** 8 de agosto de 2026
- **Estado:** aceita
- **Decisão:** `PARAMETERS.md` controla valores quantitativos, estado da evidência, fonte, responsabilidade e gate de validação.
- **Consequência:** números copiados de documentos históricos não retornam ao documento vigente sem revisão explícita.

## ADR-004 — Conflitos não são requisitos

- **Data:** 8 de agosto de 2026
- **Estado:** aceita
- **Decisão:** parâmetros incompatíveis permanecem visíveis com estado `Em conflito` até resolução pelo gate apropriado.
- **Consequência:** raio, lado de face, apoio civil, lacunas espectrais e polarimetria não podem orientar fabricação enquanto seus conflitos estiverem abertos.

## ADR-005 — Aprovação condicionada da baseline C0

- **Data:** 8 de agosto de 2026
- **Estado:** aceita
- **Decisão:** aprovar a baseline documental para orientar as ondas de correção, preservando bloqueios explícitos sobre parâmetros `Em conflito`.
- **Escopo da aprovação:** hierarquia documental, versionamento, IDs, estados de evidência e responsabilidades.
- **Fora do escopo:** aprovação de fabricação, desempenho ou resolução técnica dos conflitos C1–C3.
- **Distinções obrigatórias:** o cenário aeronáutico ilustrativo usa dois nós, enquanto o demonstrador-alvo usa três; os 90° entre as Yagis VHF e UHF representam orientação mecânica entre faixas diferentes, não duas componentes polarimétricas coerentes do mesmo sinal.

## ADR-006 — Polarimetria restrita à mesma faixa

- **Data:** 8 de agosto de 2026
- **Estado:** aceita
- **Decisão:** Jones, Stokes, RHCP e LHCP somente podem ser calculados a partir de duas portas simultâneas, ortogonais e coerentes na mesma frequência.
- **Aplicação ao demonstrador:** as Yagis VHF e UHF atuais são canais independentes de polarização única; sua montagem a 90° oferece diversidade mecânica/orientacional entre faixas, não polarimetria.
- **Expansão futura:** uma faixa poderá receber antena dual-polarizada ou par cruzado na mesma faixa, com cadeias coerentes e calibração de amplitude/fase.
- **Evidência exigida:** matriz de Jones, isolamento, cross-pol, equilíbrio de amplitude, fase relativa e deriva versus frequência, ângulo e temperatura.

## ADR-007 — LPDA VHF como candidata de banda larga

- **Data:** 8 de agosto de 2026
- **Estado:** proposta para simulação
- **Decisão:** adotar uma LPDA de 11 elementos, τ = 0,86, σ = 0,16 e elemento máximo de 2 m como baseline de simulação para aproximadamente 72–320 MHz.
- **Motivo:** uma Yagi convencional com elemento máximo de 2 m seria predominantemente estreita e centrada na parte baixa de VHF.
- **Limite:** a LPDA não substitui a Yagi no modelo físico atual até que ganho realizado, impedância, padrão, cargas e integração sejam validados.
- **Fonte dimensional:** `antenna_designs/lpda_vhf_72_320.md`.

## ADR-008 — Mastro polarimétrico de quatro canais

- **Data:** 8 de agosto de 2026
- **Estado:** proposta para simulação
- **Decisão:** avaliar dois canais VHF ortogonais a 0°/90° e dois canais UHF ortogonais a 45°/135° em um mastro estrutural comum, mantendo quatro booms e cadeias RF eletricamente independentes.
- **Calibração:** estimar o campo por faixa com a inversão regularizada de uma matriz complexa 2×2 dependente de frequência, direção e temperatura.
- **Limite:** a rotação UHF de 45° não garante isolamento; quatro portas, acoplamento e padrões embarcados devem ser resolvidos como uma única estrutura eletromagnética.
- **Fonte:** `antenna_designs/dual_band_quad_polarization_mast.md`.

## ADR-009 — Malha geodésica C2 preliminar

- **Data:** 8 de agosto de 2026
- **Estado:** proposta para verificação geométrica
- **Decisão:** substituir a subdivisão provisória de 60 faces por uma malha classe I de frequência 2 derivada de um icosaedro regular.
- **Resultado topológico:** o envelope fechado passa a ter 42 vértices, 120 arestas e 80 faces triangulares, com consistência de Euler igual a 2.
- **Corte inferior:** o corte deixa de ser controlado por “latitude” textual e passa a ser registrado como $z/R=-0{,}573576$ ou ângulo polar de 125°; o segmento cortado possui 51 vértices, 124 arestas, 74 faces e Euler igual a 1.
- **Limite:** a projeção esférica gera duas classes de corda; portanto, o lado nominal de 2 m não pode ser aplicado simultaneamente a todas as faces sem declarar a regra de escala.
- **Fonte:** `geometry/verify_radome_geometry.py`.

## ADR-010 — Lacunas deliberadas e cadeia aeronáutica dedicada

- **Data:** 8 de agosto de 2026
- **Estado:** aceita no nível arquitetural
- **Decisão:** o primeiro demonstrador não buscará cobertura espectral contínua. As faixas de 323–470 MHz e 860–960 MHz ficam deliberadamente sem cadeia receptora; a margem simulada da LPDA até aproximadamente 323 MHz não cria requisito além da faixa VHF selecionada.
- **Cadeia aeronáutica:** uma abertura ou array dedicado de 960–1215 MHz alimentará dois caminhos simultâneos e independentes: preselector de serviço em 978 MHz, limitador/LNA, ADC coerente e canal FPGA UAT; e preselector de serviço em 1090 MHz, limitador/LNA, ADC coerente e canal FPGA 1090ES.
- **Separação:** a Yagi UHF de 470–860 MHz não fundamenta recepção em 978 ou 1090 MHz. A cadeia aeronáutica também não implica cobertura contínua de toda a faixa de 960–1215 MHz.
- **Limite:** topologia da abertura, larguras de filtro, NF, IP3, faixa dinâmica, taxa de amostragem e volume de dados permanecem propostos até o dimensionamento quantitativo do C3.

## ADR-011 — Protocolos experimentais independentes

- **Data:** 8 de agosto de 2026
- **Estado:** aceita no nível arquitetural
- **Decisão:** tratar como protocolos distintos o emissor direto cooperativo ADS-B, o transmissor direto conhecido usado para calibração e a reflexão biestática de alvo.
- **Regra de evidência:** cada protocolo possui observáveis, verdade-terreno, estimador e métricas próprios. Resultados de um protocolo não validam automaticamente os demais.
- **Reflexão biestática:** exige canais simultâneos de referência e vigilância, cancelamento do caminho direto e avaliação em atraso–Doppler; a mensagem ADS-B não substitui o canal de referência do iluminador.
- **Rastreabilidade:** os protocolos são controlados por `EXP-006`, `EXP-007` e `EXP-008` em `PARAMETERS.md`.

## ADR-012 — Células tetraédricas com face externa de 2 m

- **Data:** 8 de agosto de 2026
- **Estado:** proposta geométrica; reabre C2
- **Decisão:** substituir a projeção esférica da subdivisão de frequência 2 por quatro subfaces coplanares em cada macroface icosaédrica. As 80 faces externas tornam-se triângulos equiláteros de 2 m e cada uma forma uma célula tetraédrica rasa com altura normal de 0,75 m entre o centro da face e seu ápice interno local.
- **Encaixe:** cada célula possui três paredes laterais condutivas próprias. Nas 120 arestas externas compartilhadas, as paredes vizinhas partem da mesma junta e divergem para ápices distintos, formando corredores intercelulares para alimentação, fibras ópticas, ligação equipotencial e manutenção.
- **Blindagem local:** a abertura externa permanece eletromagneticamente funcional. As outras três paredes da célula formam a gaiola de Faraday, e cada canal ortogonal possui invólucro ADC/ASIC próprio, passagens filtradas e caminho térmico condutivo.
- **Resultado geométrico:** o envelope fechado mantém 80 faces e 120 arestas, com macroaresta de 4 m, raio circunscrito de 3,8042 m e inraio de 3,0230 m. As 240 arestas laterais medem 1,3769 m, os ápices vizinhos ficam separados por 0,5435–1,1547 m e permanece um núcleo interno livre com raio mínimo de 2,2730 m.
- **Incompatibilidade registrada:** tetraedros regulares com as seis arestas de 2 m produzem 120 interpenetrações. A dimensão de 2 m controla somente as três arestas da face externa; exigir seis arestas iguais é bloqueado.
- **Limite:** o corte inferior circular e o anel de apoio da ADR-009 deixam de controlar esta candidata. C2 permanece reaberto até definir uma borda formada por módulos inteiros, dimensionar juntas, corredores, caminhos térmicos e blindagem real e recalcular a interface civil.
- **Evidência:** `geometry/verify_tetrahedral_face_geometry.py`, `figures/render_tetrahedral_face_cluster_blender.py`, `figures/build/fig16_tetrahedral_face_cluster.png` e `figures/build/radome_tetrahedral_face_cluster.blend`.

## ADR-013 — Eixo normal das Yagis e figuras independentes de idioma

- **Data:** 8 de agosto de 2026
- **Estado:** aceita como premissa arquitetural e editorial
- **Orientação mecânica:** o eixo estrutural e os booms da montagem combinada VHF/UHF são colineares com o vetor normal externo ao plano da face triangular. O suporte parte do ápice interno, atravessa o centro da abertura e prossegue para fora ao longo dessa normal.
- **Orientação transversal:** os elementos VHF e UHF permanecem mutuamente ortogonais e a montagem cruzada completa é girada em 45° ao redor da normal em relação à base tangente local da face. Assim, as direções transversais nominais são 45° e 135° na base local, sem transformar os canais de faixas diferentes em um par polarimétrico coerente.
- **Regra editorial substituída em 8 de agosto de 2026:** as edições `pt-BR` e `en` usam conjuntos localizados distintos em `figures/pt-BR/` e `figures/en/`. Ambos derivam dos mesmos mestres geométricos, mas títulos, rótulos e chaves visuais aparecem no idioma da edição. Esta regra substitui a tentativa anterior de publicar imagens sem texto, cuja leitura se mostrou insuficiente.
- **Evidência:** `figures/localize_figures.py`, `figures/render_radome_blender.py`, `figures/render_tetrahedral_face_cluster_blender.py`, `figures/generate_updated_figures.py`, `figures/en/` e `figures/pt-BR/`.

## ADR-014 — Célula receptora absorvedora como hipótese de baixa observabilidade

- **Data:** 9 de agosto de 2026
- **Estado:** inovação arquitetural proposta; desempenho não demonstrado
- **Hipótese:** combinar Yagis VHF/UHF expostas, que não sofrem a perda de transmissão do casco, com uma célula piramidal interna individualmente blindada e revestida por material absorvedor. A abertura conduz a energia útil ao receptor, enquanto a terminação absorvedora proposta busca reduzir reflexões internas, acoplamento entre células e reradiação pela abertura.
- **Assinatura de emissão:** por ser exclusivamente receptor, o RADOME não gera iluminação nem varredura RF. Comparado a um radar ativo equivalente, possui necessariamente menor detectabilidade por emissão; qualquer energia atribuível à sua presença é espalhamento secundário de sinais externos, não uma transmissão originada pelo nó.
- **Ressalva física:** assinatura de emissão e assinatura de espalhamento são grandezas distintas. Paredes Faraday condutivas, isoladamente, refletem energia; Yagis, boom, juntas e cabos também espalham. A redução adicional de RCS pela geometria e pelo absorvedor deve ser medida nas frequências, polarizações e ângulos de interesse.
- **Evidência exigida:** modelo EM do conjunto aberto e revestido; balanço de potência incidente–refletida–absorvida–recebida; $S_{11}$ da abertura; eficácia de blindagem; acoplamento entre células; RCS monoestática e biestática angular com e sem absorvedor; ganho, ruído e padrão embarcado; ensaios OTA em câmara e campanha externa.
- **Limite operacional:** a discrição por ausência de emissão própria é uma propriedade da arquitetura. A magnitude da redução da assinatura de espalhamento e qualquer capacidade operacional de defesa aérea permanecem dependentes de ensaio; não se afirma invisibilidade absoluta.
- **Anterioridade incorporada:** Oh et al. (2026) já demonstram integração em pacote de antena UHF, parede metálica de isolamento e radome GFRP de baixa perda. Portanto, parede isolante mais radome não é reivindicada como novidade; a hipótese candidata fica limitada à combinação específica de Yagis VHF/UHF externas ortogonais, boom normal à face, célula piramidal interna blindada/absorvedora e operação distribuída exclusivamente receptora.

## ADR-015 — Custo--desempenho e geometria probabilística multiestática

- **Data:** 9 de agosto de 2026
- **Estado:** hipótese arquitetural; custo e precisão não demonstrados
- **Decisão econômica:** tratar antenas externas, casco potencialmente menos exigente em transparência multifaixa, ausência de transmissor próprio e manutenção modular como fontes candidatas de redução de custo. Comparar por custo de ciclo de vida e desempenho normalizado, incluindo as penalidades de exposição ambiental e multiplicação de canais.
- **Decisão geométrica:** atraso excedente eco--referência define elipsoide biestático; AOA, potência calibrada, Doppler/FDOA e polarização coerente na mesma faixa fornecem restrições adicionais. A recepção associada do mesmo eco por múltiplas antenas/faces e por radomes sincronizados acrescenta informação ao estimador; em mínimos quadrados ponderados, a covariância não aumenta e diminui estritamente nas direções observáveis em que a nova medição não é redundante. Essa propriedade é tratada como consequência matemática da fusão e da propagação multivariada de incertezas conforme JCGM 102:2011, não com o verbo modal ``pode''.
- **Decisão temporal:** as faces de cada radome compartilham uma base temporal central, e os nós são referenciados à época comum da rede. GNSS, referência de frequência, White Rabbit, holdover local e calibração de atraso operam simultaneamente e são verificados continuamente para sustentar timestamping e associação do eco entre canais e nós.
- **Proibição:** não afirmar baixo custo, valor numérico de incerteza ou localização exata antes de orçamento rastreável e campanha com verdade-terreno. A redução de incerteza por informação válida adicional deve ser preservada como propriedade do modelo; o ensaio quantifica sua magnitude.

## ADR-016 — Sítios presumidamente conhecidos por sensoriamento remoto

- **Data:** 9 de agosto de 2026
- **Estado:** premissa permanente do modelo de ameaça
- **Decisão:** presumir que qualquer implantação será eventualmente localizada, fotografada e cartografada por rivais com sensoriamento remoto óptico ou SAR. Coordenadas, silhueta e presença física do radome não são tratadas como segredos duráveis.
- **Consequência arquitetural:** proteção e continuidade não dependem de invisibilidade visual ou ausência de eco. Dependem de operação sem transmissão própria, distribuição e redundância entre nós, segurança física/cibernética, manutenção modular, isolamento de dados e recuperação após perda de uma estação.
- **Valor da passividade:** mesmo com o sítio catalogado, a ausência de iluminação RF própria reduz a informação disponível sobre atividade, modo de operação, cobertura instantânea e dados coletados.
- **Validação:** exercícios de perda/degradação de nó, análise de continuidade da cobertura, inventário de assinaturas ópticas/térmicas/RF e revisão periódica do modelo de ameaça.

## ADR-017 — Jamming como fonte não cooperativa observável

- **Data:** 9 de agosto de 2026
- **Estado:** premissa arquitetural; desempenho a validar por classe de sinal
- **Decisão:** tratar energia de jamming recebida não apenas como interferência a suprimir, mas também como emissão direta não cooperativa a detectar, classificar, associar e geolocalizar por múltiplas faces e nós.
- **Observáveis:** potência e ocupação espectral, AOA, timestamp, TDOA quando a forma de onda permitir e FDOA/Doppler. Estados sucessivos alimentam a estimativa de posição e vetor de movimento do centro de emissão.
- **Vantagem passiva:** maior potência, largura de banda ou ciclo de trabalho empregados contra radares ativos fornecem maior energia direta ao receptor passivo, aumentando a observabilidade eletromagnética da fonte dentro das faixas e da faixa dinâmica cobertas.
- **Limite:** não equiparar automaticamente fonte de jamming e aeronave. Emissores direcionais, coerentes, rebocados, descartáveis, distribuídos ou stand-off podem saturar canais, criar falsos ângulos e deslocar o centro aparente de emissão.
- **Validação:** `EXP-011` deve medir probabilidade de interceptação, classificação, saturação/bloqueio, erros AOA/TDOA/FDOA e consistência de trajetória, preservando captura bruta anterior à supressão de interferência.

## ADR-018 — Paginação aproximada entre as edições

- **Data:** 9 de agosto de 2026
- **Estado:** decisão editorial aceita
- **Decisão:** configurar a edição brasileira ABNTEX2 em 11 pt, `openany` e `oneside`, preservando a árvore independente por idioma e o conteúdo técnico equivalente.
- **Resultado:** a edição brasileira passou de 53 para 36 páginas e a inglesa permaneceu com 35 páginas. Foram eliminadas as páginas vazias de alinhamento de capítulos e as folhas pré-textuais em branco mantidas por `twoside`.
- **Limite:** não forçar a última página de diferença por redução de figuras, margens ou espaçamento. A diferença residual decorre do volume linguístico e da composição ABNT da bibliografia e é preferível à distorção editorial.

## ADR-019 — Autoria única e controle editorial

- **Data:** 9 de agosto de 2026
- **Estado:** decisão editorial permanente
- **Decisão:** José Augusto M de Andrade Jr. é o único autor das duas edições autoritativas do artigo RADOME. A seleção e formulação das ideias, a estrutura, a redação aprovada e as determinações de compilação pertencem exclusivamente ao autor. Referências bibliográficas, software e ferramentas de assistência à pesquisa, redação, tradução, ilustração ou compilação são meios de apoio, não coautores, e seu conteúdo somente integra o artigo mediante determinação e aprovação final do autor.
- **Consequência:** as capas devem identificar nominalmente apenas José Augusto M de Andrade Jr. como autor. Metadados, novas edições, traduções e materiais derivados não podem atribuir coautoria a projetos, organizações, ferramentas ou assistentes sem decisão expressa posterior do autor.

## ADR-020 — Célula receptora de bancada: PLUTO+ e Orange Pi (Spectrum3D)

- **Data:** 25 de dezembro de 2026
- **Estado:** proposta de implementação do demonstrador; nada montado nem medido
- **Decisão:** cada célula receptora do radome é implementada, na bancada e no demonstrador, pelo conjunto do projeto Spectrum3D (repositório `jamaj69/Spectrum3D`): uma SDR **PLUTO+** (AD9363 com dois canais de recepção coerentes, Zynq 7010, Ethernet gigabit, 70 MHz–6 GHz) com antenas de banda larga nos **dois** canais, que dividem a recepção, e uma **Orange Pi dedicada à célula**, que consolida e refina a detecção.
- **Hierarquia:** célula (PLUTO+ e Orange Pi) → **computador central do radome**, que consolida as detecções já pré-processadas de todas as células → fusão multiestática entre os radomes (dois ou três em pontos elevados, com enlaces de alta velocidade), usando as emissoras existentes como iluminação.
- **Tempo:** todas as células de um radome compartilham a base temporal central da ADR-015, de modo que suas detecções fiquem altamente correlacionadas no tempo. A distribuição da referência de frequência e do PPS até cada PLUTO+, e a entrada de relógio externo da placa, ficam a confirmar.
- **Fluxo de dados:** o pré-processamento na Orange Pi da célula minimiza o fluxo até o computador central; a captura bruta fica restrita a janelas de evento. Derivado: a baseline RF-014 (25 MS/s, I/Q 16+16 bit, 2 canais) gera 1,6 Gbit/s, acima do enlace gigabit da PLUTO+, o que exige redução na própria célula.
- **Relação com a geometria:** a célula do Spectrum3D é a candidata de prateleira para cumprir, no demonstrador, a função dos invólucros ADC/ASIC por face da ADR-012 (MEC-004); a correspondência entre células receptoras e faces tetraédricas ainda não está definida.
- **Limites:** ADC de 12 bits; a faixa oficial do AD9363 é 325–3800 MHz e a de 70 MHz–6 GHz depende de configuração fora da especificação; não cobre HF nem VHF abaixo de 70 MHz. A coerência entre células distintas depende do relógio comum. Nenhum desempenho foi medido.
- **Evidência:** `Spectrum3D/docs/plano.md` (etapa E6) e `Spectrum3D/docs/anuncios/sdr/README.md` (PLUTO+, decisão de compra de 25 de dezembro de 2026).

## ADR-021 — Computador central do radome dirige as células receptoras

- **Data:** 25 de dezembro de 2026
- **Estado:** decisão arquitetural; algoritmos, interface e desempenho a simular e medir
- **Decisão:** o computador central de cada radome mantém o **catálogo das emissoras padrão**, com posição exata, frequência e potência, e conhece a intensidade com que cada célula receptora (ADR-020) recebe cada uma. Cada célula está apontada para uma direção específica em 3D. O central **dirige a Orange Pi de cada célula**: indica a emissora a usar como iluminação, o atraso e a direção previstos do sinal direto, o mapa do padrão daquela direção, as janelas de atraso e Doppler, o tempo de integração e os limiares. A célula devolve somente o que foge do padrão, como aeronaves, drones e outros objetos.
- **Padrão em duas camadas:** o fundo fixo (sinais diretos e ecos estacionários), aprendido por célula e atualizado lentamente; e o tráfego conhecido, em que ecos associados a aeronaves com ADS-B são marcados como explicados. Um eco em movimento sem identificação é candidato de interesse.
- **Fluxo resolvido por processamento na célula:** a emissão direta não é descartada, pois é a referência da correlação; ela é cancelada no canal dos ecos junto com os ecos fixos. A cadeia decimação para a banda ocupada → cancelamento → correlação atraso × Doppler → CFAR → comparação com o padrão reduz a saída da célula de 1,6 Gbit/s (RF-014) para uma lista de detecções. Emissoras digitais podem ser demoduladas para reconstruir a referência. As emissões diretas seguem por um catálogo leve de emissores (frequência, direção, potência, tempo), porque também são observáveis (ADR-017; separação direta/biestática da ADR-011).
- **Catálogo:** base natural no inventário do subprojeto `geoespacial/` (Anatel: sítios SMP e radiodifusores com coordenadas). As emissoras de posição conhecida também servem para calibração contínua de ganho, fase e direção de cada célula.
- **Direcionamento:** uma detecção numa célula leva o central a mandar células e radomes vizinhos observarem o mesmo ponto, com janela estreita e integração mais longa. Comandos e detecções são de baixa vazão; captura bruta só em janelas de evento pedidas pelo central.
- **Limites:** o custo de processamento da correlação em tempo real na célula, as taxas de detecção e de falso alarme e o ganho do direcionamento não estão estimados; o simulador da célula (etapa E8 do Spectrum3D) é o primeiro passo. Nenhuma alegação de desempenho.
- **Evidência:** `Spectrum3D/docs/plano.md`, seção "Célula do Radome" (pipeline, controle pelo central, interface preliminar de comando e detecção, etapa E8).

## ADR-022 — Primeiro ensaio de campo em rede: duas células a ~50 km, com GPS e PPS

- **Data:** 25 de dezembro de 2026
- **Estado:** plano de ensaio; nada comprado, montado nem medido
- **Decisão:** o primeiro ensaio de campo do radome em rede usa **duas células receptoras (ADR-020) em dois pontos a ~50 km um do outro**, uma célula por ponto, antes do demonstrador de três nós. A linha de base de 50 km é a metade do cenário nominal de 100 km da cena de dois nós.
- **Ordem:** o simulador da célula (etapa E8 do Spectrum3D) vem primeiro. Depois, uma célula num ponto só, detectando aeronaves com uma emissora de TV digital e conferindo com o ADS-B. Em seguida, as duas células a ~50 km, cada uma gravando as detecções com carimbo de tempo, com a fusão feita depois, fora de linha. Por último, o enlace entre os pontos e o computador central em tempo real (ADR-021).
- **Pontos:** os dois veem a **mesma emissora forte** (TV digital de preferência) e um **espaço aéreo comum** com tráfego, a partir de pontos elevados com visada livre. A escolha usa o inventário do `geoespacial/`: radiodifusores da Anatel, aeroportos e relevo TOPODATA. A verdade de referência é o ADS-B, por receptor local (RTL-SDR em 1090 MHz) ou pelos dados públicos do OpenSky Network, dentro do protocolo `EXP-008` (reflexão biestática) e separada do `EXP-006` (emissor direto).
- **Referência de tempo:** **um módulo de GPS de temporização com PPS por célula** (u-blox NEO-M8T), em vez de GPSDO. Justificativa:
  - **dentro da célula,** o canal de referência e o de vigilância passam pelo mesmo oscilador local e pelo mesmo relógio de amostragem da PLUTO+, de modo que o erro de frequência do cristal se cancela na correlação; o atraso e o Doppler biestáticos não dependem de relógio externo;
  - **entre as células,** a fusão de detecções exige só a hora (microssegundos sobram: uma aeronave anda ~0,25 m por milissegundo) e a posição de cada célula, que o GPS dá.
- **Quando o GPSDO volta a ser exigido:** com processamento coerente entre células, isto é, correlação das amostras brutas de pontos diferentes (TDOA do próprio sinal) ou combinação em fase de células de um mesmo radome. Esse caso permanece sob a base temporal da ADR-015.
- **Interface de relógio da PLUTO+** (documentação dos projetos abertos, a conferir na placa recebida):
  - **oscilador interno:** VCTCXO de 40 MHz e 0,5 ppm;
  - **entrada externa:** conector IPEX, nível máximo de 3,3 V, jumper EXCLK ao GND e `fw_setenv refclk_source external`. Nas Pluto, 10 MHz não trava de forma estável (estável de 20 a 80 MHz), e um GPSDO de 10 MHz exige um multiplicador para 40 MHz;
  - **PPS:** sem entrada dedicada. O firmware aberto `plutoplus-gps-timing` usa o MIO9 (PPS) e a UART1 no MIO12/MIO13 (NMEA), e opcionalmente o pino F20 da lógica (banco de 1,8 V) para marcar a primeira amostra de cada captura;
  - **nível das E/S da barra:** 1,8 V ou 3,3 V, a confirmar no esquema antes de qualquer ligação. Isso completa a pendência de relógio externo da ADR-020.
- **Custo:**
  - **por célula:** R$ 4.333,30 no checkout de 25 de dezembro de 2026 (PLUTO+ Pacote 6 e Orange Pi 5 Max 8 GB, com frete, imposto de importação e ICMS);
  - **módulo NEO-M8T:** R$ 144–224 na busca, antes dos impostos;
  - **GPSDO com OCXO, se vier a ser exigido:** R$ 467–1.145 na busca.
- **Limites:** sem desempenho medido; detecção, falso alarme, resolução e o erro do carimbo de tempo na PLUTO+ ficam para o ensaio. O módulo de GPS não oferece *holdover*: sem GPS, o carimbo e a correção do cristal se perdem em segundos.
- **Evidência:** `Spectrum3D/docs/plano.md`, seção "Teste de campo: duas células a ~50 km (E9)"; `Spectrum3D/docs/anuncios/gpsdo/README.md` (relógio da PLUTO+, opções e preços, fontes).
