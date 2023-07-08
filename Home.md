Welcome to the KoboldCpp-SuperAGI wiki!

To run this with KoboldCpp back end:

1. Change config_template.yaml to config.yaml

2. In config.yaml, set BACKEN to "KoboldCpp"

3. In config.yaml, set CUSTOM_ENDPOINT to "/api/v1/generate?" (no streaming supported, yet)

4. In config.yaml, set OPENAI_API_BASE to "http://0.0.0.0:5001" (or whichever port you're running kobolcpp on)

4. Launch KoboldCpp backen as usual.

5. Launch SuperAGI.

6. Done. Best of luck!

In reality, the default prompts won't work very well on local llms (in general). They should most likely follow the "INSTRUCT/RESPONSE" pattern. 