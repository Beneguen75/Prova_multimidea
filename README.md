Uma empresa responsável pelo monitoramento remoto de ambientes nevessita de um sistema que permita transmitir imagens em tempo real, 
manter um registro local do conteúdo enviado e acompanhar o desemprenho da reprodução no dispositivo destinatário. 
Desenvolca, utilizando C ou C++  e as bibliotecas do GStreamer, duas aplicações responsáveis pela transmissão e pela revepção de vídeo.
A aplicação tranmissora deverá gerar um fluxo de vpideo a partir de uma única fonte, armazenar seu conteúdo em um arquivo de vídeo
e transmiti-lo simultaneamente  ao destinatário. Decerá permitir a configuração do endereço de destino, da porta de comunicação 
e de pelo menos dois parâmetros relavionados à qualidade do cídeo. A aplicação receptora deverá receber e reproduzir o fluxo transmitido,
apresentando informações sobre a taxa de quadros durante a reprodução. Ambas as aplicações decerão permitir o encerramento adequado de suas
operações, garantindo que o arquivo produzido permaneça disponível para reprodução após o término da transmissão. Elabore um diagrama
representando a arquitetura das pipelines implementadas.

Entrega: vódigo-fonte das aplicações, arquivo de vídeo produzido, diagrama e instruções para exevução. A comunicação poderá ser realizada no próprio computador ou entre dispositivos distintos.
