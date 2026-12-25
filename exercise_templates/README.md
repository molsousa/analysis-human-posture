# Implementação

Esta pasta contém os arquivos .json que define como cada exercício irá funcionar durante a detecção. Com isso, não é necessário alterar o códigos dos demais arquivos Python quando se trata do ângulo correto dos exercícios e feedback personalizado ao usuário.

## Arquivos

### [***pushup.json***](https://github.com/molsousa/analise-postura-humana/blob/main/exercise_templates/pushup.json):

Este arquivo define as regras para o exercício de flexão. Ele instrui o PostureAnalyzer — uma classe contida em [*pose_detector.py*](https://github.com/molsousa/analise-postura-humana/blob/main/src/pose_detector.py) — sobre o que medir e como avaliar o desempenho.

**Detalhes da seção:**

#### “*name*”
- Função: Simplesmente o nome do exercício que será exibido na tela e nos relatórios.

#### “*main_angle*”
- Função: Define qual ângulo é o principal para a contagem de repetições. No caso das flexões, o movimento de dobrar e esticar o cotovelo é o que define uma repetição. O código é inteligente o suficiente para usar “left_elbow_angle” se o lado esquerdo estiver mais visível para a câmera.

#### “*angle_definitions*”
- Função: Um dicionário que define todos os ângulos que queremos monitorar durante este exercício. Cada chave é um nome para o ângulo, e o valor é uma lista de três pontos de referência do MediaPipe. O ponto central é sempre o vértice do ângulo.

#### “*right_elbow_angle*” e “left_elbow_angle”
- Medem a flexão do cotovelo.

#### “*body_line_angle*”
- Mede o alinhamento do corpo, verificando se o ombro, o quadril e o tornozelo formam uma linha reta. É fundamental para uma postura correta.

#### “*rules*”
- Função: Contém a lógica principal de como o exercício é avaliado.

#### “*state_change*” 
- Define os limites para a máquina de estados que conta as repetições.

#### “*down_angle*”
- Para que o sistema considere que você iniciou a descida (estado = ‘down’), o ângulo do cotovelo deve ser menor que o valor especificado em graus.

#### “*up_angle*”
- Para que o sistema conte a repetição e considere que você voltou à posição inicial (estado = ‘up’), o ângulo do cotovelo deve ser maior que o valor especificado em graus.

#### “*feedback*”
- Uma lista de regras para feedback de postura em tempo real.
    - A única regra aqui verifica o “*body_line_angle*”.

#### “*message*”
- “Mantenha o corpo reto!”: A mensagem que será exibida se sua postura estiver incorreta.

#### “*zones*”
- Define o que constitui uma postura correta. Se o ângulo estiver fora da “zona verde” (“mín.”, “máx.”), é acionado um aviso de erro. Um ângulo de 180 graus pode representar um corpo perfeitamente reto.

### [***squat.json***](https://github.com/molsousa/analise-postura-humana/blob/main/exercise_templates/squat.json):

Este arquivo define as regras para o exercício Agachamento.

**Detalhes da seção:**

#### “*name*”
- Função: O nome do exercício a ser exibido.

#### “*main_angle*”
- Função: Para agachamentos, o ângulo principal que define a repetição é o ângulo de flexão do joelho.

#### “*angle_definitions*”
- Função: Define os ângulos a serem monitorados.

#### “*right_knee_flexion*” e “*left_knee_flexion*”
- Medem a profundidade do agachamento pela flexão dos joelhos.

#### “*right_ankle_dorsiflexion*” e “*left_ankle_dorsiflexion*”: 
- Medem a flexão do tornozelo. Um ângulo correto aqui geralmente indica que o usuário está mantendo os calcanhares no chão e possui boa mobilidade.

#### “*rules*”
- Função: Contém as regras de avaliação.

#### “*state_change*”
- Define os limites para a contagem.

#### “*down_angle*”
- O ângulo do joelho deve ser menor que o valor em graus especificado (*ângulo_para_baixo* deve ser menor que *ângulo_para_cima*) para iniciar a fase de descida.

#### “*up_angle*”
- O ângulo do joelho deve ser maior que o valor em graus especificado (quase em pé) para concluir a repetição.

#### “*feedback*”
- Lista de regras de postura.

    ##### Primeira regra (profundidade):

    - Verifica o ângulo do joelho (“right_knee_flexion”).

#### “*message*”
- “Insufficient depth. Squat deeper.”: Exibido se o ângulo não estiver na zona correta.

#### “*zones*”
- A “zona verde” (“min”, “max”) define uma boa profundidade de agachamento. Se, durante a descida, o ângulo do joelho do usuário permanecer acima de 120 graus, o erro será acionado.
