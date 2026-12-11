FROM python:3.12-slim
LABEL org.opencontainers.image.source="https://github.com/yoonjae26/ai-robot-escort"
LABEL org.opencontainers.image.description="StepMap: 보도 파손 위치와 위험도를 지도와 신고서로 보여주는 CLI"
LABEL org.opencontainers.image.licenses="MIT"
WORKDIR /app
COPY pyproject.toml README.md config.yaml ./
COPY stepmap ./stepmap
RUN pip install --no-cache-dir .
ENTRYPOINT ["stepmap"]
CMD ["--help"]
