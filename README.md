# Qual peça comprar?

Programa para Windows que lê as peças do computador e recomenda o upgrade compatível.
O usuário escolhe só **a peça** e **a finalidade** (jogos, escritório ou edição); notebook/desktop,
tipo de memória, socket e slots são detectados automaticamente.

## Telas

| Recomendação de memória RAM | Recomendação de armazenamento |
|---|---|
| ![Recomendação de memória RAM para jogos](docs/prints/01_recomendacao_memoria.png) | ![Recomendação de SSD para jogos](docs/prints/02_recomendacao_armazenamento.png) |

| Recomendação de placa-mãe (notebook) | Meu computador |
|---|---|
| ![Recomendação de placa-mãe de notebook](docs/prints/03_recomendacao_placa_mae.png) | ![Resumo do hardware detectado](docs/prints/04_meu_computador.png) |

## Como rodar

Use um ambiente virtual só para este projeto. O `PyQt-Fluent-Widgets` (versão PyQt5) e o
`PySide6-Fluent-Widgets` gravam na mesma pasta `qfluentwidgets`: se os dois estiverem no mesmo
Python, um sobrescreve o outro e a janela trava ao abrir.

```
python -m venv %USERPROFILE%\.venvs\upgrade-hardware
%USERPROFILE%\.venvs\upgrade-hardware\Scripts\activate
pip install -r requirements.txt
python app.py
```

Requer Windows (a leitura do hardware usa WMI via PowerShell) e Python 3.10+.

## Diagnóstico

`python app.py --diagnostico` (ou `QualPecaComprar.exe --diagnostico`, ou o `Gerar diagnostico.bat`
da versão compilada) grava em `diagnostico.txt` tudo o que o Windows informou do hardware.

## Gerar o executável

```
pip install pyinstaller
pyinstaller app.py --name QualPecaComprar --onedir --windowed --icon assets\blasync.ico ^
  --add-data "dados;dados" --add-data "assets;assets" ^
  --exclude-module PyQt5 --exclude-module PyQt6 --exclude-module tkinter
```

O resultado fica em `dist\QualPecaComprar`; compacte essa pasta inteira para enviar.

## Arquivos

| Arquivo | Função |
|---|---|
| `app.py` | Janela (PySide6 + PyQt-Fluent-Widgets) |
| `scanner.py` | Lê o hardware pelo Windows |
| `upgrade.py` | Transforma o hardware detectado em recomendações |
| `recomendador.py` | Filtra e ordena os modelos do catálogo |
| `dados/catalogo.json` | Catálogo de modelos (editável) |
| `assets/` | Identidade visual Blasync Technology: banner, símbolo e ícone |

## Testes

```
python -m unittest
```

## Observações

- As notas 0–10 do catálogo são estimativas relativas, não benchmarks; especificações conferidas até 2025.
- O Windows não informa o tamanho do slot M.2, slots livres de SSD nem a potência da fonte: o programa avisa para conferir.
- A interface usa PyQt-Fluent-Widgets (GPLv3): uso interno é livre; distribuir para terceiros exige liberar o código sob GPL ou licença comercial do autor.

## Licença

Distribuído sob a licença [GNU GPL v3.0](LICENSE).
