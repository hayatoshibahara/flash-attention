# flash-attention

## Colab install

[Releases](https://github.com/Dao-AILab/flash-attention/releases)のバージョンに環境を合わせる

`flash_attn-2.8.3+cu12torch2.8cxx11abiTRUE-cp312-cp312-linux_x86_64.whl`

```sh
!nvidia-smi # 12.4
!python --version # 3.12.12
%pip install -U torch==2.8.0 torchvision==0.23.0 torchaudio==2.8.0 # 2.8.0
%pip install flash-attn --no-build-isolation
```