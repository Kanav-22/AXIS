# AXIS Project Instructions for Codex

This repository is for AXIS: Adaptive eXplainable Inspection System.

Build the project stage by stage. Do not attempt full hardware integration in one step.

Important rules:
- Start with a mock/demo mode first.
- The project must run without hardware initially.
- Keep all code modular and readable.
- Use Python for AI, dashboard, MQTT, RAG, Modbus, and Raspberry Pi logic.
- Do not hardcode API keys, WiFi passwords, PLC IPs, or secrets.
- Use config.yaml or environment variables for configuration.
- Add basic tests wherever possible.
- Real PLC/servo code must always include a mock/safety flag.
- Do not run real hardware actions unless explicitly enabled.

Project stages:
1. Repository skeleton
2. Mock demo
3. ViT defect detection
4. Grad-CAM explainability
5. TFT predictive maintenance
6. DiCE counterfactual explanations
7. RAG corrective advisory
8. Raspberry Pi deployment
9. ESP32 MQTT integration
10. PLC/Modbus/servo integration
11. Streamlit dashboard
12. Documentation and viva material
