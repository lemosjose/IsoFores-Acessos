Abordando o problema da mesma forma que o dataset de compras foi abordado, utilizei o sns para plottar gráficos e marcar anomalias, no entanto, esse dataset é bem diferente, eu testei com diversas contaminations para detectar como o modelo se comporta, facilmente uma contamination muito alta normalizava dados que claramenete se mostravam anômalos, no entanto, uma muito baixa passava a dar muitas falsas anomalias, como o ip diferente do habitual está entre 0 e 1, é um dataset muito propenso a dar falsos positivos quanto à anomalia de uma sessão. Exige uma boa experimentação com a configuração do parâmetro `contamination`

Respostas das Questões: 
1. Sessões que durem muito (em minutos) e que venham de fora do IP habitual. sessões com diversas páginas acessadas (acima de 60) e em um IP fora do habitual e Sessões fora do horário comum, percebi mais precisão com um número de `contamination` mais próximo de 0.5, mas mantive o 0.3 para mostrar como uma contamination baixa gera uma modelagem dos pontos/das anomalias um bocado estranho para a nossa intuição.

2. Poucos dados no "setor" classificado como anômalos, mesmo que sejam razoavelmente proximos, a maioria dos dados do dataset estão muito concentrados em um unico setor, todos eram IPs diferentes do habitual, e se concentravam em uma parte também anômala no eixo y. 

3. Não. Um ponto em tentativas de login em IPs diferentes do habitual demonstra isso, com somente uma tentativa de login, dificilmente um algoritmo de bruteforce acertaria uma senha (mesmo que ruim) na primeira tentativa. Diversos pontos podem demonstrar somente uma sessão atípica, mas ainda de um usuário legítimo, o modelo pode errar e se baseia especialmente na distribuição dos dados, nenhum deles tem uma dimensão associada ao fato no dataset.

![Tentativas de Login por sessão](assets/tentativas_login.png)

4. Especialmente sessões que usuários fizeram fora do ip habitual, que podem ocorrer em uma viagem, um dispositivo móvel conectado em outra rede fora da rede doméstica ou 5G, sessões atípicas em geral que não venham necessariamente de uma invasão externa. 

5. Como o exemplo citado em sala e como ocorre diretamente em diversos serviços, um email é enviado ao usuário caso um login venha de um ip diferente do habitual, pedindo para o usuário confirmar a sessão, uma ligação a um numero registrado em caso ainda mais atípicos, como os pontos com muitas tentativas de login.
