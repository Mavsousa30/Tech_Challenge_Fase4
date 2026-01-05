# Tech Challenge - Fase 4 (IADT)

Sistema integrado de análise de vídeo com reconhecimento facial, detecção de emoções, análise de atividades e detecção de anomalias.

## 📋 Funcionalidades

Este projeto implementa um sistema completo de análise de vídeo que:

1. **Reconhecimento Facial**: Identifica e rastreia rostos únicos, atribuindo IDs consistentes
2. **Análise de Emoções**: Detecta emoções usando DeepFace (feliz, triste, neutro, etc.)
3. **Detecção de Atividades**: Categoriza movimento em três níveis:
   - `idle`: baixa intensidade de movimento
   - `moving`: movimento moderado
   - `abrupt_movement`: movimento intenso/abrupto
4. **Detecção de Anomalias**: Identifica picos anormais de movimento usando análise estatística
5. **Geração de Relatórios**: Produz vídeo anotado, arquivo JSONL de eventos e relatório em Markdown

## 🔧 Requisitos

- Python 3.8 ou superior
- macOS, Linux ou Windows
- Webcam (opcional, para vídeo em tempo real)
- 4GB+ de RAM recomendado (DeepFace e TensorFlow são pesados)

## 📦 Instalação

### 1. Criar ambiente virtual

Navegue até a pasta do projeto:

```bash
cd "Tech Challenge"
```

Crie um ambiente virtual:

```bash
python3 -m venv venv
```

### 2. Ativar o ambiente virtual

**macOS/Linux:**
```bash
source venv/bin/activate
```

**Windows:**
```cmd
venv\Scripts\activate
```

### 3. Instalar dependências

Instale as dependências necessárias:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

**Nota sobre dlib**: Se houver problemas na instalação do `dlib`, você pode precisar do CMake instalado:

**macOS:**
```bash
brew install cmake
```

**Ubuntu/Debian:**
```bash
sudo apt-get install cmake build-essential
```

**Windows:**
Baixe o CMake do site oficial: https://cmake.org/download/

### 4. Verificar instalação

Verifique se todas as dependências foram instaladas:

```bash
pip list
```

Você deve ver: opencv-python, mediapipe, face-recognition, deepface, tensorflow, numpy, etc.

## 🚀 Como Executar

### Uso Básico

Processar um vídeo e gerar relatórios:

```bash
python tech_challenge.py --input caminho/para/video.mp4
```

### Gerar vídeo anotado

Para gerar um vídeo de saída com as anotações visuais:

```bash
python tech_challenge.py --input video.mp4 --write-annotated-video
```

### Opções avançadas

```bash
python tech_challenge.py \
    --input video.mp4 \
    --output-dir ./resultados \
    --write-annotated-video \
    --frame-skip 2 \
    --emotion-every-n 15 \
    --anomaly-k 3.0 \
    --max-frames 1000
```

### Parâmetros disponíveis

| Parâmetro | Descrição | Padrão |
|-----------|-----------|--------|
| `--input` | Caminho do vídeo de entrada (obrigatório) | - |
| `--output-dir` | Pasta de saída para resultados | `./out` |
| `--write-annotated-video` | Gera vídeo anotado (annotated.mp4) | False |
| `--frame-skip` | Processa 1 a cada N frames | 1 |
| `--max-frames` | Limite de frames (0 = sem limite) | 0 |
| `--emotion-every-n` | Calcula emoção a cada N frames | 10 |
| `--anomaly-k` | Limiar k para anomalias (mean + k*std) | 3.0 |

### Exemplos práticos

**1. Processamento rápido (pula frames):**
```bash
python tech_challenge.py --input video.mp4 --frame-skip 3
```

**2. Teste com poucos frames:**
```bash
python tech_challenge.py --input video.mp4 --max-frames 300
```

**3. Análise completa com vídeo de saída:**
```bash
python tech_challenge.py \
    --input video.mp4 \
    --output-dir ./analise_completa \
    --write-annotated-video
```

## 📊 Arquivos de Saída

Após a execução, o script gera três arquivos na pasta de saída:

### 1. `events.jsonl`

Arquivo JSONL (JSON Lines) com eventos frame a frame:

```json
{
  "frame_idx": 42,
  "timestamp_s": 1.4,
  "faces": [
    {
      "track_id": 1,
      "face_id": 1,
      "bbox": [100, 50, 200, 150],
      "emotion": "happy",
      "emotion_score": 0.89
    }
  ],
  "activity": {"label": "moving", "score": null},
  "motion_energy": 5.32,
  "is_anomaly": false,
  "anomaly_baseline_mean": 4.2,
  "anomaly_threshold": 8.5
}
```

### 2. `report.md`

Relatório consolidado em Markdown com:
- Metadados do vídeo (resolução, FPS, duração)
- Estatísticas de processamento
- Número e timestamps de anomalias detectadas
- Distribuição de atividades (idle/moving/abrupt_movement)
- Distribuição global de emoções
- Emoção dominante por pessoa (face_id)

### 3. `annotated.mp4` (opcional)

Vídeo com anotações visuais incluindo:
- Bounding boxes ao redor de rostos detectados
- Labels com track_id, face_id e emoção
- Indicadores de atividade e energia de movimento
- Alertas de anomalia

## 🎯 Dicas de Performance

1. **Frame-skip**: Para vídeos longos, use `--frame-skip 2` ou `--frame-skip 3` para processar mais rápido
2. **Emotion-every-n**: Aumente para 15-20 se a análise de emoção estiver muito lenta
3. **Max-frames**: Use para testes rápidos com `--max-frames 500`
4. **Vídeo anotado**: Só use `--write-annotated-video` quando realmente necessário (consome bastante processamento)

## 🐛 Solução de Problemas

### DeepFace não encontra rostos

- O DeepFace pode falhar em crops muito pequenos ou de baixa qualidade
- Isso é normal e o script continua executando
- Ajuste a qualidade do vídeo de entrada se possível

### "No module named 'cv2'"

```bash
pip install opencv-python
```

### Erro com dlib no Windows

Instale uma versão pré-compilada:
```bash
pip install https://github.com/jloh02/dlib/releases/download/v19.22/dlib-19.22.99-cp39-cp39-win_amd64.whl
```
(Ajuste `cp39` para sua versão do Python)

### TensorFlow muito lento

- Certifique-se de que está usando a versão correta para seu sistema
- Para Mac M1/M2, considere `tensorflow-macos` e `tensorflow-metal`

## 📝 Observações Importantes

- **DeepFace é pesado**: A primeira execução pode demorar enquanto baixa modelos pré-treinados
- **Privacidade**: Os encodings faciais são temporários e não são salvos em disco
- **Precisão**: A detecção de anomalias melhora com vídeos mais longos (mais dados estatísticos)
- **Recursos**: O processamento pode consumir bastante CPU/RAM, especialmente com TensorFlow

## 📚 Dependências Principais

- **OpenCV**: Manipulação de vídeo e imagens
- **MediaPipe**: Detecção de rostos
- **face_recognition**: Reconhecimento facial via encodings
- **DeepFace**: Análise de emoções
- **TensorFlow**: Backend para modelos de deep learning
- **NumPy**: Operações numéricas

## 👨‍💻 Autor

Marco Aurelio Vilela Sousa - IADT Fase 4

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais no Tech Challenge da Fase 4.
