# HP LaserJet P1102w no Windows 10/11

A HP LaserJet P1102w ainda funciona no Windows 10 e 11. Quando o driver "não instala", quase sempre a impressora está presa no modo **HP Smart Install**: ela aparece para o Windows só como um CD virtual, e não como impressora.

Este repositório tem:

| Arquivo | O que é |
| --- | --- |
| [TUTORIAL.md](TUTORIAL.md) | Passo a passo completo: diagnóstico, como desligar o Smart Install de vez e problemas comuns |
| [HP_P1102w_Instalador.zip](HP_P1102w_Instalador.zip) | Drivers originais da HP para as duas revisões da P1102w e um script `INSTALAR.bat` |

## Instalação rápida

1. Baixe o [HP_P1102w_Instalador.zip](HP_P1102w_Instalador.zip) e extraia.
2. Clique com o botão direito em `INSTALAR.bat` e escolha **Executar como administrador**.
3. Conecte a impressora no USB.

Se ela continuar aparecendo como CD ("HP Smart Install"), desative o Smart Install na impressora. Veja a [seção 3 do tutorial](TUTORIAL.md#3-solução-definitiva-desligar-o-smart-install-na-impressora).

## Revisões suportadas

| Revisão | ID USB | Driver | Versão |
| --- | --- | --- | --- |
| P1102w de 2010 | 03F0:032A | HP LaserJet Professional P1102w | 3.0.1.17829 |
| P1102w de 2012 | 03F0:102A | HP LaserJet Professional P 1102w | 5.0.1.56496 |

Somente **Windows 64 bits**.

## Integridade

SHA-256 do `HP_P1102w_Instalador.zip`:

```
01B51B6E06A362B4716741502222046D4FDEA8A029159F679D213DF7058422C8
```

Para conferir:

```powershell
Get-FileHash .\HP_P1102w_Instalador.zip -Algorithm SHA256
```

Os pacotes de driver não foram modificados. Os arquivos `.cat` mantêm a assinatura digital original da Microsoft (Windows Hardware Compatibility Publisher).

## Aviso

Projeto independente, sem vínculo com a HP Inc. Os drivers pertencem à HP e estão aqui só para facilitar a instalação de uma impressora antiga. Use por sua conta e risco, sem garantia. Se você representa a HP e quer a remoção dos arquivos, abra uma issue.
