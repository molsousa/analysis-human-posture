# Implementação

Esta pasta contém todos os arquivos necessários para a lógica de implementação do algoritmo. São arquivos que executam a lógica para a detecção de pontos-chave, o filtro de suavização e o relatório de análise de postura.

## Arquivos-fonte

- [***angle_utils.py***](https://github.com/molsousa/analise-postura-humana/blob/main/src/angle_utils.py)

    **Função:** Utilitário matemático.

    - Um módulo simples que contém a função calculate_angle_3d.

    - Calcula o ângulo em graus entre três pontos 3D no espaço.

    - Isola a matemática vetorial do restante da lógica de análise, mantendo o código mais limpo e organizado.

- [***config.py***](https://github.com/molsousa/analise-postura-humana/blob/main/src/config.py)

    **Função:** Este arquivo centraliza as constantes e configurações utilizadas em diferentes partes do projeto. Ele define:

    - As cores (em BGR) para cada tipo de feedback (CORRECT, WARNING, CRITICAL).

    - O nome do diretório onde os relatórios de sessão são salvos (por exemplo, logs).

    - Isso permite que você altere facilmente a aparência e o comportamento do aplicativo sem precisar modificar o código principal.

- [***kalman_smoother.py***](https://github.com/molsousa/analise-postura-humana/blob/main/src/kalman_smoother.py)

    **Função:** Filtro avançado de pontos-chave.

    - Este é um dos componentes mais importantes para a qualidade da detecção. Ele recebe os pontos-chave brutos do PoseDetector e os refina.

    - Suaviza a oscilação natural das detecções.

    - Estima a posição dos pontos-chave que estão ocultos.

    - Implementa uma heurística de simetria para que os membros ocultos se movam de forma realista junto com seus equivalentes visíveis.

    - Aplica amortecimento de velocidade para impedir que pontos ocultos “se percam” e se desloquem pela tela.

- [***pose_detector.py***](https://github.com/molsousa/analise-postura-humana/blob/main/src/pose_detector.py)

    **Função:** Encapsulamento do MediaPipe Pose.

    - Essa classe funciona como um wrapper para a biblioteca MediaPipe Pose. Sua função é isolar toda a lógica de detecção de pose em um único local.

    - Recebe uma imagem e retorna a lista de pontos-chave 3D detectados.

    - Se, no futuro, quisermos substituir o MediaPipe por outro modelo de estimativa de pose, apenas este arquivo precisará ser modificado, mantendo o restante do projeto sem alterações.
 
- [***posture_analysis.py***](https://github.com/molsousa/analise-postura-humana/blob/main/src/posture_analysis.py)

    **Função:** Esta é a classe que contém a lógica de negócios principal do projeto.

    - Carrega e interpreta as regras do exercício a partir de um arquivo .json.

    - Implementa a máquina de estados (para cima/para baixo) para contar repetições, focando apenas no lado mais visível do corpo.

    - Analisa os ângulos do corpo em tempo real e os compara com as regras para gerar feedback sobre a postura (por exemplo, “Mantenha o corpo reto!”).

    - Detecta a orientação geral do corpo (horizontal/curvado vs. vertical/em pé).

    - Colete os erros de uma repetição e os comunique ao Relatório ao final de cada ciclo.
 

- [***report.py***](https://github.com/molsousa/analise-postura-humana/blob/main/src/report.py)

    **Função:** Gerador de resumo da sessão

    - Esta classe é responsável por criar o relatório final que pode ser lido pelo usuário.

    - Ela recebe dados consolidados de cada repetição (se foi correta, quais erros ocorreram) do PostureAnalyzer.

    - Ao final da sessão, ela agrega todas essas informações para gerar um arquivo .txt com:

    - Estatísticas gerais (total de repetições, % de precisão).

    - Uma lista dos erros posturais mais comuns.

    - Dicas sobre em quais partes do corpo se concentrar para corrigir esses erros.
