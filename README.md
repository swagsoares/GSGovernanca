# Wildfire Monitoring GS 2026.1

POC integrada para monitoramento de incêndios florestais (Wildfire), com arquitetura separada por módulos para Frontend, Vision, Quantum, IoT e RPA, com foco em Governança em IA e Business Analytics.

## Clone do repositório

```bash
git clone https://github.com/swagsoares/GSGovernanca.git
cd GSGovernanca
```

## Setup por ambiente

### 1) Frontend (ambiente padrão)

```bash
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate   # Windows
pip install -r requirements.txt
```

### 2) Vision (ambiente isolado)

```bash
python -m venv venv_vision
source venv_vision/bin/activate  # Linux/macOS
# venv_vision\Scripts\activate   # Windows
pip install -r vision/requirements_vision.txt
```

### 3) Quantum (ambiente isolado)

```bash
python -m venv venv_quantum
source venv_quantum/bin/activate  # Linux/macOS
# venv_quantum\Scripts\activate   # Windows
pip install -r quantum/requirements_quantum.txt
```

### 4) IoT (Arduino IDE)

- Abra o arquivo `iot/esp32_wildfire_sensor.ino` na Arduino IDE ou Wokwi.
- Configure placa ESP32 e bibliotecas necessárias de Wi-Fi/MQTT.

### 5) RPA

- O módulo RPA usa o mesmo ambiente do Frontend (`requirements.txt`).
- Script principal: `rpa/orchestrator.py`.

## Como rodar cada módulo (terminais separados)

### Frontend (Streamlit)

```bash
source venv/bin/activate
streamlit run frontend/app.py
```

### Vision (Notebook)

```bash
source venv_vision/bin/activate
jupyter notebook vision/wildfire_classification.ipynb
```

### Quantum (Notebook)

```bash
source venv_quantum/bin/activate
jupyter notebook quantum/qml_sensor_analysis.ipynb
```

### IoT

- Execute o sketch `iot/esp32_wildfire_sensor.ino` via Arduino IDE/Wokwi.

### RPA

```bash
source venv/bin/activate
python rpa/orchestrator.py
```
