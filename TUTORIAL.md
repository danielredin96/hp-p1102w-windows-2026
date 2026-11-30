# Como instalar a HP LaserJet P1102w no Windows 10/11 (Smart Install travado)

Atualizado em 30/11/2026

A HP LaserJet P1102w ainda funciona no Windows 10 e 11. Quando o driver "não instala", quase sempre a impressora está presa no modo **HP Smart Install**, e não sem suporte.

Nesse modo, ao ligar o USB, a impressora se apresenta ao Windows só como um **CD virtual** com o instalador da HP. O Windows nunca vê uma impressora, então qualquer driver instalado fica sem dispositivo para usar.

Este tutorial mostra como confirmar o problema, como resolvê-lo de forma definitiva e como levar o driver para outros computadores. Vale para as duas revisões da P1102w: a de 2010 e a mais nova, de 2012.

## 1. Diagnóstico: a impressora está no modo Smart Install?

Se ela aparece como CD e não como impressora, é o Smart Install. Com a impressora ligada no USB, abra o **PowerShell** e rode:

```powershell
Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -match 'VID_03F0' -or $_.FriendlyName -match 'LaserJet|Smart Install' } | Format-Table Status, Class, FriendlyName -AutoSize
```

| O que aparece | Significado |
| --- | --- |
| "USB Mass Storage Device" e "HP Smart Install USB Device" (classe CDROM) | Presa no Smart Install: o Windows só vê um CD |
| "Suporte de impressão USB", "USB Composite Device" e "P1100 USB EWS Device Driver" | Modo impressora: o driver consegue funcionar |

Outros sinais do Smart Install:

- Em **Dispositivos e Impressoras**, a P1102w aparece em "Dispositivos" com ícone de CD, e não em "Impressoras".
- Surge uma unidade de CD de cerca de 16 MB com `SISetup.exe`, `internalsw.exe` e `properties.ini`.
- Uma impressora adicionada manualmente na porta USB001 dá erro ao imprimir.

O ID USB também mostra qual revisão você tem: **03F0:032A** é a P1102w de 2010, e **03F0:102A** é a revisão mais nova.

## 2. Solução rápida: rodar o instalador que está na impressora

Num computador sem bloqueio de CD, o instalador que está no CD virtual da própria impressora instala o driver e coloca a impressora em modo impressora em cerca de 1 minuto.

1. Abra o **Explorador de Arquivos** e entre na unidade de CD "HP Smart Install".
2. Execute o `SISetup.exe` e aceite o aviso de administrador. O arquivo tem assinatura digital válida da HP.
3. Siga as telas. Ao terminar, a impressora aparece em **Impressoras**, e o instalador costuma imprimir uma página de teste sozinho.
4. Se pedir para reiniciar, pode responder "Não". A impressora já funciona.

O comando abaixo encontra a unidade e abre o instalador direto:

```powershell
$cd = (Get-CimInstance Win32_CDROMDrive | Where-Object Name -match 'Smart Install').Drive; Start-Process "$cd\SISetup.exe"
```

**Limitação:** isso resolve só no computador onde foi feito. Em outro PC, a impressora volta a aparecer como CD. Para resolver de vez, use a seção 3.

## 3. Solução definitiva: desligar o Smart Install na impressora

A opção **"Habilitar HP Smart Install em USB"**, no painel web da impressora, desliga o Smart Install de vez. A configuração fica gravada na impressora, e ela passa a aparecer como impressora em qualquer computador. O painel só abre pela rede, então a P1102w precisa ficar no Wi‑Fi por alguns minutos.

**Passo 1: conectar a impressora ao Wi‑Fi.** Com o driver já instalado por USB (seção 2), abra no menu Iniciar **HP LaserJet Professional P1100 Series → Configuração sem fio**. Escolha a sua rede e digite a senha.

**Passo 2: descobrir o IP da impressora.** Use uma destas opções:

- Segure o botão **Ir** (seta) por cerca de 5 segundos. Ela imprime uma página de configuração com o endereço IP.
- Ou procure na rede com o PowerShell. Troque `192.168.1` pelo início do IP da sua rede (veja com `ipconfig`):

```powershell
$rede = '192.168.1'; $c = @{}; 1..254 | ForEach-Object { $t = New-Object Net.Sockets.TcpClient; $c[$_] = $t; $null = $t.BeginConnect("$rede.$_", 80, $null, $null) }; Start-Sleep -Milliseconds 1500; 1..254 | ForEach-Object { if ($c[$_].Connected) { $ip = "$rede.$_"; try { if ((Invoke-WebRequest "http://$ip/SSI/index.htm" -UseBasicParsing -TimeoutSec 4).Content -match '1102') { "P1102w encontrada em $ip" } } catch {} }; $c[$_].Close() }
```

**Passo 3: desativar o Smart Install.**

1. No navegador, abra `http://<IP da impressora>`.
2. Vá na aba **Configurações**, seção **Configuração do sistema**.
3. Mude **"Habilitar HP Smart Install em USB"** para **Não**.
4. Confira que **"Restaurar configurações de fábrica"** está **desmarcado** e clique em **Aplicar**.
5. Recarregue a página para confirmar que a opção ficou em "Não".

Não confunda com a aba **HP Smart Install**: ela só oferece o download do driver e não tem a opção de desligar.

**Passo 4: tirar a impressora do Wi‑Fi (opcional).** Se ela vai ficar só no USB, aperte o **botão de Wi‑Fi** da impressora até a luz azul apagar. Pelo navegador não dá: o painel web esconde a opção de desligar o Wi‑Fi.

**Passo 5: testar.** Desligue e ligue a impressora e conecte o USB em qualquer computador que tenha o driver. Ela deve aparecer direto em **Impressoras**.

## 4. Levar o driver para outros computadores

Depois que o driver funciona em um PC, dá para copiar o pacote dele do repositório de drivers do Windows e instalar em outras máquinas sem internet e sem o CD.

As duas revisões da P1102w usam drivers diferentes, e o driver antigo não reconhece a impressora nova. Inclua os dois no pacote:

| Revisão | ID USB | Nome do driver | Versão |
| --- | --- | --- | --- |
| P1102w de 2010 | 03F0:032A | HP LaserJet Professional P1102w | 3.0.1.17829 |
| P1102w de 2012 | 03F0:102A | HP LaserJet Professional P 1102w (com espaço) | 5.0.1.56496 |

**Passo 1: localizar os pacotes no PC onde o driver funciona.** Cada revisão tem dois pacotes: `hp1100.inf` (a impressora) e `mvusbews.inf` (o componente USB).

```powershell
Get-ChildItem C:\Windows\System32\DriverStore\FileRepository -Directory | Where-Object Name -match '^(hp1100|mvusbews)\.inf'
```

**Passo 2: copiar as pastas.** Copie cada pasta encontrada para um pendrive ou pasta compartilhada, organizada assim:

```
Driver\
  v3_2010\impressora\   (hp1100.inf de 2010)
  v3_2010\ews_usb\      (mvusbews.inf de 2010)
  v5_2012\impressora\   (hp1100.inf de 2012)
  v5_2012\ews_usb\      (mvusbews.inf de 2012)
```

O comando `pnputil /export-driver` pode falhar com "Os dados são inválidos" nesses drivers antigos. Copiar a pasta do repositório funciona, e os arquivos `.cat` mantêm a assinatura digital válida.

**Passo 3: criar o `INSTALAR.bat`.** Salve este script ao lado da pasta `Driver`:

```bat
@echo off
net session >nul 2>&1
if %errorlevel% neq 0 (
    echo Execute como ADMINISTRADOR.
    pause
    exit /b 1
)
pnputil /add-driver "%~dp0Driver\v3_2010\impressora\hp1100.inf" /install
pnputil /add-driver "%~dp0Driver\v3_2010\ews_usb\mvusbews.inf" /install
pnputil /add-driver "%~dp0Driver\v5_2012\impressora\hp1100.inf" /install
pnputil /add-driver "%~dp0Driver\v5_2012\ews_usb\mvusbews.inf" /install
echo Pronto. Conecte a impressora no USB.
pause
```

**Passo 4: instalar na outra máquina.** Clique com o botão direito em `INSTALAR.bat`, escolha **Executar como administrador** e conecte a impressora. O Windows escolhe o driver certo para cada revisão. O pacote serve só para **Windows 64 bits**.

O pacote instala só o driver. Se a impressora ainda estiver com o Smart Install ligado, ela continua aparecendo como CD. Faça a seção 3 primeiro.

## 5. Problemas comuns

| Sintoma | Causa | O que fazer |
| --- | --- | --- |
| O CD da impressora dá "Acesso negado", ou aparece sem letra e com `MediaLoaded: False` | Política de domínio da empresa bloqueia unidades de CD | Não tente burlar a política. Desative o Smart Install pela rede (seção 3) ou peça à TI para rodar o `SISetup.exe` |
| O utilitário da HP (`mvhtmlcfg64.exe`) abre em branco | Ele só mostra as páginas de Wi‑Fi, e não carrega com algumas revisões | Use o painel web no navegador, pelo IP (seção 3) |
| Aparecem filas extras, como "P1102w\_1", em uma porta IP | O software da HP cria sozinho uma fila de rede quando a impressora está no Wi‑Fi | Depois de desligar o Wi‑Fi, remova a fila extra em Dispositivos e Impressoras |
| Impressora adicionada manualmente na porta USB001 dá erro | A impressora ainda está no modo Smart Install, então não há impressora na porta | Remova essa fila e desative o Smart Install (seção 3) |
| O driver instala com "Já existe no sistema", mas a impressora não aparece | O driver está certo; a impressora é que ainda está no modo CD | Desative o Smart Install (seção 3) e reconecte o USB |
| O painel web mostra "Erro de memória suprim. 10.0000" | A impressora não consegue ler o chip do toner, comum com cartucho compatível ou remanufaturado | Ela continua imprimindo; só deixa de mostrar o nível do toner |
| O painel web não oferece opção para desligar o Wi‑Fi | A opção fica escondida quando o acesso é pela própria rede | Use o botão de Wi‑Fi da impressora |

Para confirmar que deu certo, rode de novo o comando da seção 1. Devem aparecer "Suporte de impressão USB" e "P1100 USB EWS Device Driver", e não mais "HP Smart Install USB Device".
