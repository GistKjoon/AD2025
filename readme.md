# ===== Core scientific stack =====
numpy==1.23.5
scipy==1.9.3
pandas==2.0.3
matplotlib==3.5.3
python-dateutil==2.9.0.post0
pytz==2024.1

# ===== Jupyter / Dev =====
ipykernel==6.29.5
ipython==8.12.3
ipywidgets==8.0.2
jupyter_client==8.6.2
jupyter_core==5.7.2
jupyterlab-widgets==3.0.3
prompt_toolkit==3.0.47
pyzmq==26.2.0
traitlets==5.14.3
stack-data==0.6.3
Pygments==2.18.0
debugpy==1.8.5
nest-asyncio==1.6.0
platformdirs==4.2.2
wcwidth==0.2.13

# ===== ML / DL =====
scikit-learn==1.2.2
joblib==1.2.0
threadpoolctl==3.5.0

# (TensorFlow for Apple Silicon — 표준 TF 대신)
tensorflow-macos==2.12.0
tensorflow-metal==1.0.0
# 주의: TF가 자체적으로 keras/tensorboard/flatbuffers/protobuf 등 호환 버전을 설치하므로
# 별도 고정핀은 두지 않습니다.

# ===== Networking / Auth / Misc =====
requests==2.32.3
charset-normalizer==3.3.2
urllib3==2.2.2
idna==3.8
certifi==2024.8.30
requests-oauthlib==1.3.1
oauthlib==3.2.0
rsa==4.9
google-auth==2.11.0
google-auth-oauthlib==0.4.6

# ===== Low-level / Utils =====
cffi==1.17.1
pycparser==2.22
typing_extensions==4.12.2
kiwisolver==1.4.4
Pillow==9.2.0
parso==0.8.4
pickleshare==0.7.5
pure_eval==0.2.3
comm==0.2.2
colorama==0.4.6
tornado==6.4.1
tqdm==4.66.5
MarkupSafe==2.1.1
Markdown==3.4.1
fonttools==4.37.1
wrapt==1.14.1
zipp==3.20.1
importlib-metadata==4.12.0
pyasn1==0.4.8
pyasn1-modules==0.2.8
portalocker==2.10.1
matplotlib-inline==0.1.7
packaging==24.1
opt-einsum==3.3.0
gast==0.4.0
google-pasta==0.2.0
absl-py==1.2.0
decorator==5.1.1
executing==2.1.0
psutil==6.0.0

# ===== 제거/비권장 목록(참고) =====
# - tensorflow==2.9.2, tensorflow-estimator==2.9.0, tensorboard==2.9.1
# - tensorflow-io-gcs-filesystem==0.31.0 (mac ARM 미배포 → 필요시 0.34.0 이상)
# - brotlipy (빌드 문제 잦음 → 미사용)
# - flatbuffers/protobuf 고정핀(충돌 유발 가능 → TF에 맡김)
# - pywin32 (Windows 전용)
# - intel/oneAPI/mkl/tbb 계열 패키지 전부 (mac ARM 미배포)
# - torch/torchvision/torchaudio 고정핀 (+cpu)  ← 파이토치는 별도 설치 권장
