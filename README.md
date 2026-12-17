### Hi, I'm Mokhtar Ben Jemaa

Engineering student in **Industrial Computing & Automation** at INSAT (Tunis), 4th year.
I connect AI to industrial systems: PLCs, machine vision and predictive maintenance, from the sensor to the actuator.

**Open to part-time and remote roles in industrial AI / automation.**

#### Featured projects

| Project | What it does | Result |
|---|---|---|
| [**AI + PLC visual inspection station**](https://github.com/MokhtarBenJemaa/inspection-station) | PatchCore anomaly detection decides OK/NOK; a CODESYS Ladder PLC tracks each part (OPC UA from Python, Modbus to Factory I/O) and the pusher ejects bad ones. Trained on good parts only. | Image AUROC 1.000, pixel AUROC 0.986, 66 ms per image (RTX 2050) on MVTec AD *bottle* |
| [**Early failure warning on a metro compressor**](https://github.com/MokhtarBenJemaa/n8n-quality-agent) | Real MetroPT-3 data replayed as a live stream; a PCA model served by FastAPI and orchestrated by n8n emails the engineer before a failure. Protocol fixed in advance, test run once. | 2 of 3 air leaks warned 36–47 h ahead; 0.63 false alarms per week (vs 133 for the previous rules) |
| [**Turbofan remaining useful life**](https://github.com/MokhtarBenJemaa/predictive-maintenance-rul) · [live demo](https://mokhtarbenjemaa.github.io/predictive-maintenance-rul/) | Ensemble of 5 Transformers predicting engine life from sensor history, with a calibrated 80% range, on all four NASA CMAPSS sets. | FD001 RMSE 13.06; the true RUL falls inside the 80% range for 78–86% of test engines |
| [**AssistAble**](https://github.com/MokhtarBenJemaa/AssistAble) | Team project: one web app with four assistive tools (OCR reader, voice chatbot, accessible indoor navigation, French Sign Language). My part: the sign-language module. | LLM gloss pipeline, 108-entry sign dictionary, fingerspelling fallback |

#### Stack

- **Industrial:** CODESYS, TIA Portal (S7-1200, PLCSIM), Ladder / ST, OPC UA, Modbus TCP, Factory I/O, MATLAB / Simulink
- **AI:** Python, PyTorch, anomalib, OpenCV, scikit-learn, time series, anomaly detection
- **Deployment:** FastAPI, Flask, n8n, Streamlit, React, Docker, GitHub Actions, AWS (basics)

#### Contact

[LinkedIn](https://www.linkedin.com/in/mokhtar-ben-jemaa-6b2293361/) · benjemaamokhtar2004@gmail.com
