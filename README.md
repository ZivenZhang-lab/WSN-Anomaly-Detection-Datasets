# WSN Anomaly Detection Datasets

## 1. Introduction

This repository provides two real-world datasets (LoRa-OSD and Zigbee-OSD) for spatio-temporal anomaly detection in Wireless Sensor Networks (WSNs). Both datasets were collected from independently deployed wireless sensor networks in outdoor and indoor environments.

These datasets can be used for research on multivariate time series anomaly detection, cross-modal correlation anomaly detection, and inter-node spatial correlation anomaly detection.

## 2. Dataset Description

### 2.1 LoRa-OSD

The LoRa-OSD dataset was collected from an outdoor environmental monitoring system based on the LoRa communication protocol. The system consists of 14 wireless sensor nodes that collect temperature, humidity, and voltage measurements.

- Deployment environment: Outdoor
- Communication protocol: LoRa
- Number of sensor nodes: 14
- Sensor measurements: Temperature, humidity, and voltage
- Sampling interval: 30 seconds
- Collection period: November 26, 2024 – January 7, 2025

### 2.2 Zigbee-OSD

The Zigbee-OSD dataset was collected from a low-power wireless sensor network based on the Zigbee communication protocol. The network consists of 12 sensor nodes deployed in a university laboratory building. The original acquisition system collects temperature, humidity, light intensity, and voltage measurements.

- Deployment environment: Indoor
- Communication protocol: Zigbee
- Number of sensor nodes: 12
- Original sensor measurements: Temperature, humidity, light intensity, and voltage
- Collection period: March 20, 2025 – March 25, 2025

## 3. Dataset Statistics

The released NumPy arrays have the following dimensions:

| Dataset | Environment | Nodes | Modalities | Time Steps |
| --- | --- | ---: | ---: | ---: |
| LoRa-OSD | Outdoor | 14 | 3 | 93,469 |
| Zigbee-OSD | Indoor | 12 | 3 | 16,833 |

## 4. Data Format

The datasets are stored in NumPy (.npy) format. Each dataset is represented as a three-dimensional array with the following structure:

**(N, M, T)**

where:

- N denotes the number of sensor nodes.
- M denotes the number of sensor modalities.
- T denotes the number of time steps.

The array element data[i, j, t] represents the measurement of the j-th modality at the i-th sensor node at time step t.

## 5. Data Preprocessing and Anomaly Injection

The data preprocessing procedure used in the corresponding study includes missing-value imputation, timestamp alignment, noise filtering, and standardization. A sliding-window strategy is subsequently employed to construct model input samples.

Two suspicious spike segments in the released cleaned Zigbee array were repaired using linear interpolation.

To evaluate anomaly detection methods under different anomaly patterns, five types of synthetic anomalies are constructed during the experimental stage:

- Point anomalies
- Contextual anomalies
- Collective anomalies
- Cross-modal correlation anomalies
- Inter-node spatial correlation anomalies

The anomaly injection ratio used in the experiments is 2%.

## 6. Usage

Download and extract the compressed dataset archive:

**WSN-Anomaly-Detection-Datasets.rar**

The datasets can be loaded using Python and NumPy.

```python
import numpy as np

data = np.load("your_dataset.npy")

print("Dataset shape:", data.shape)
print("Number of nodes:", data.shape[0])
print("Number of modalities:", data.shape[1])
print("Number of time steps:", data.shape[2])

print(data)
```

Replace `your_dataset.npy` with the corresponding dataset filename.

## 7. Citation

If you use these datasets in your research, please cite this repository and the corresponding paper.

Detailed citation information will be provided upon publication.

## 8. License

The LoRa-OSD and Zigbee-OSD datasets are licensed under the Creative Commons Attribution 4.0 International (CC BY 4.0) License.

Users are free to share and adapt the datasets, provided that appropriate credit is given to the original authors.

For more details, please refer to the [LICENSE](./LICENSE) file.
