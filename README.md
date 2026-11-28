A ferramenta faz três coisas: escuta o som do Windows, transforma cada pedacinho em uma "impressão digital" e compara com as que você gravou antes.

1. Captura do áudio
Quando você clica em Capturar áudio do Windows, o navegador abre a janela de compartilhar tela. Ao marcar "Compartilhar áudio do sistema", ele entrega à página o mesmo som que sai nas suas caixas, sem passar pelo microfone. A ferramenta ignora o vídeo e usa só o áudio. Nada é enviado para servidor nenhum.

2. A impressão digital do som
Cerca de 20 vezes por segundo, a ferramenta olha o som daquele instante e mede quanta energia existe em 32 faixas de frequência, dos graves aos agudos (de 80 Hz a 12 kHz). Isso gera uma lista de 32 números, que mostra o "desenho" do som naquele momento.
Depois ela tira a média e normaliza esses números. Por isso o volume não importa: o mesmo som baixo ou alto gera quase o mesmo desenho.
Quadros muito silenciosos são tratados como vazios, para o ruído de fundo não atrapalhar.

3. Gravar referências
Quando você clica em Gravar Escolher ou Gravar Derrubar em um ID, a ferramenta guarda por 2,5 segundos esses desenhos, tira o silêncio do começo e do fim e salva no navegador. Esse é o "gabarito" daquele ID. Quanto mais amostras de cada som você gravar, melhor ela reconhece.

4. Reconhecer ao vivo
A ferramenta guarda os últimos 3 segundos do que está tocando. A cada instante, ela desliza cada gabarito por esse trecho e mede a semelhança, de 0% a 100%. O melhor encaixe de cada som vira a porcentagem, e os 3 maiores aparecem em Resultado ao vivo.
Abaixo de 50% mostra "nenhum som parecido". Com 75% ou mais, o resultado entra no histórico com data e hora. Se o ID estiver marcado com ⭐, ela também apita.

O que ela não faz

Ela não tem os sons do jogo. Só reconhece o que você gravou, então com a biblioteca vazia não identifica nada.
Ela compara sons parecidos, não é uma garantia. Dois IDs com sons muito próximos podem ficar com porcentagens perto uma da outra, e aí vale olhar os dois primeiros resultados.
Música ou outros sons tocando junto atrapalham, porque entram na captura do sistema. O melhor é deixar o jogo e o resultado sem muito som por cima.

Onde ficam os dados
Referências, marcações de importante e histórico ficam no navegador do seu computador. O arquivo sons-referencia.json do botão Exportar guarda só as referências, para você levar a outro PC.
