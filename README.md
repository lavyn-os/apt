# Repositório de pacotes do Lavyn OS

Pacotes assinados dos [programas do Lavyn OS](https://github.com/lavyn-os/programas). No Lavyn OS as atualizações
chegam pela **Vitryn**. Em outro Debian 13 (ou mais novo):

```bash
sudo install -d /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/lavyn-os.gpg https://lavyn-os.github.io/apt/lavyn-os.gpg
echo "deb [signed-by=/etc/apt/keyrings/lavyn-os.gpg] https://lavyn-os.github.io/apt estavel main" | sudo tee /etc/apt/sources.list.d/lavyn-os.list
sudo apt update
sudo apt install lavyn2-calculadora lavyn2-tempo lavyn2-relogio lavyn2-calendario lavyn2-investimentos lavyn2-viagens
```

Impressão digital da chave: `CBDB 4344 8352 E0C9 4518  BB21 269E 31D2 52E4 4F62`
