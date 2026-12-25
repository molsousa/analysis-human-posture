# Análise de postura humana em exercícios de calistenia

Este repositório contém um projeto para analisar postura humana em exercícios de calistenia utilizando a biblioteca MediaPipe Pose. O objetivo do projeto é informar ao usuário se o mesmo está realizando os exercícios de forma correta a fim de evitar lesões. Inicialmente o algoritmo detecta flexões e agachamentos.

A implementação do projeto é parte de pesquisa científica desenvolvida no Laboratório de Computação Gráfica (LabCG) na Universidade Estadual do Oeste do Paraná (Unioeste). Antes da implementação, fora publicado um artigo no Congresso Latino-Americano de Software Livre e Tecnologias Abertas (Latinoware), na qual pode ser acessado via o link: [Análise e orientação de postura em exercícios de calistenia utilizando estimação de pose humana](https://doi.org/10.5753/latinoware.2024.245728).

## Implementação

* O algoritmo foi implementado todo em Python utilizando a biblioteca MediaPipe Pose e Kalman Filter como biblioteca auxiliar para detecção de pontos e suavizar a performance do algoritmo. Para acessar a implementação do Kalman Filter, segue o repositório: [Filterpy](https://github.com/rlabbe/filterpy).

* [*posture_analysis*](https://github.com/molsousa/analise-postura-humana/blob/main/src/posture_analysis.py) é um arquivo que faz a análise geral dos exercícios. Todas as orientações fornecidas ao usuário estão reunidas neste arquivo. Para os limiares dos exercícios, foram criados modelos na pasta [*exercise_templates*](https://github.com/molsousa/analise-postura-humana/tree/main/exercise_templates), que detalha os ângulos que o usuário deve seguir.

* Os demais arquivos são auxiliares do arquivos principal descrito acima. Você pode entender a função principal de cada arquivo acessando o arquivo README em cada pasta.

* O algoritmo auxilia o usuário informando se sua postura está regular ou não. Ele conta as repetições e, ao final, gera um relatório que mostra as flexões corretas, as flexões com postura incorreta e a(s) articulação(oẽs) que causaram a postura incorreta.

## Arquivos-fonte na pasta raiz

- [***main.py***](https://github.com/molsousa/analise-postura-humana/blob/main/main.py)

    **Função:** Este é o script que você executa para iniciar o aplicativo. Suas principais responsabilidades são:

    - Interpretar os argumentos da linha de comando (qual exercício e qual vídeo/câmera usar).

    - Inicializar todos os objetos principais: PoseDetector, PostureAnalyzer, KalmanSmoother e Relatorio.

    - Abrir a fonte de vídeo e executar o loop principal que processa quadro a quadro.

    - Coordenar o fluxo de dados em cada quadro: detectar -> suavizar -> analisar.

    - Gerenciar toda a parte de visualização, desenhando o esqueleto e os textos de feedback na tela usando o OpenCV.

    - Chamar o método para salvar o relatório ao final da sessão.
 
- [***server.py***](https://github.com/molsousa/analise-postura-humana/blob/main/server.py)

## Exemplos de uso dos principais módulos

Exemplos práticos de como usar os principais módulos do projeto para detecção e análise da postura humana.

### 1. Detecção de pose com o MediaPipe

```python
from src.pose_detector import MediaPipePoseDetector
import cv2

# Initialize the detector
detector = MediaPipePoseDetector()

# Upload an image for analysis
image = cv2.imread('example.jpg')

# Detect pose
keypoints, pose_landmarks = detector.detect_pose(image)

# Draw landmarks on the image
detector.draw_landmarks(image, pose_landmarks)
cv2.imwrite('landmarks_image.jpg', image)
```

### 2. Cálculo dos ângulos do corpo

```python
from src.angle_utils import calculate_angle_3d

# Example of detected keypoints (x, y, z, visibility)
keypoints = [
    (0.1, 0.2, 0.0, 0.99), # point 0
    (0.2, 0.3, 0.0, 0.98), # point 1
    (0.3, 0.4, 0.0, 0.95), # point 2
    # ...
]

# Calculate angle between three points
angle = calculate_angle_3d(keypoints, 0, 1, 2)
print(f"Angle between points: {angle:.2f} degrees")
```

### 3. Suavização de pontos com Kalman Filter

```python
from src.kalman_smoother import KalmanPointFilter

# Initialize filter for a point (e.g., right knee)
filter = KalmanPointFilter(landmark_index=14, R=10, Q=1.0) # index according to MediaPipe

# Update filter with observation of the current frame
filter.update(keypoints[14])

# Predict next smooth position
smooth_point = filter.predict()
print("Smoothed point:", smooth_point)
```

### 4. Análise de postura e contagem de repetições

```python
from src.posture_analysis import PostureAnalyzer
from src.pose_detector import MediaPipePoseDetector

# Initialize detector and analyzer
detector = MediaPipePoseDetector()
analyzer = PostureAnalyzer('exercise_templates/squat.json', detector)

# Flow example: receiving keypoints from a video frame
keypoints, _ = detector.detect_pose(image)

# Analyze posture
# (In actual use, call PostureAnalyzer's own methods for exercise processing)
# The main method is to process keypoints frame by frame and update repetition and feedback states.
```

### 5. Geração do relatório da sessão

```python
from src.report import Log

# Initialize report
config = {
    'name': 'Squat'
}
log = Log(exercise_config=config)

# Save data from a repetition
rep_num = 1
rep_ok = True
rep_errors = set()
log.save_rep(rep_num, rep_ok, rep_errors)

# Generate summary file
log.save()
```

### 6. Como usar modelos de exercícios

Os arquivos `.json` na pasta `exercise_templates/` definem regras e ângulos para cada exercício.
Exemplo de como criar um novo modelo:

```json
{
  "name": "New Exercise",
  "main_angle": "any_angle",
  "angle_definitions": {
    "any_angle": ["POINT1", "POINT2", "POINT3"]
  },
  "rules": {
    // ... regras específicas
  }
}
```

---

Inicie o `PostureAnalyzer` com o caminho para o novo modelo, para que ele utilize as regras personalizadas.

---

### Recomendações

- Sempre consulte os arquivos README dentro das pastas para entender a lógica de cada módulo.
- Para adaptar novos exercícios, crie um novo arquivo `.json` com as regras e os ângulos desejados.
- As funções de cada módulo possuem docstrings explicativas; consulte-as para obter detalhes sobre parâmetros e valores de retorno.


## Como usar

* Você deve instalar a versão 3.11 do Python e garantir que ela esteja acessível nas variáveis de ambiente. Se não tiver certeza da sua versão do Python, execute:

        python --version

* Você deve instalar as bibliotecas listadas no `requeriments.txt`

        pip install -r requirements.txt


* Recomenda-se salvar os vídeos na pasta “[**videos/**](https://github.com/molsousa/analise-postura-humana/tree/main/videos)” para evitar o uso de um caminho mais longo durante a execução.

* Para usar o algoritmo, digite o seguinte comando no terminal:

        python main.py --exercise exercise_templates/<exercício> --video videos/<video>

* Se você quiser usar uma webcam em vez de um vídeo pré-gravado, basta excluir o texto após *--video*, por exemplo:

        python main.py --exercise exercise_templates/<exercício>
  
