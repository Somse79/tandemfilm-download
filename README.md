# Fritfald.dk Tandemredigering

Program til Windows, der klipper film fra tandemspring.

**[Hent programmet](https://github.com/Somse79/tandemfilm-download/raw/main/Tandemfilm-installation.exe)**, og åbn filen. Den henter resten (cirka 365 MB) og installerer programmet, så computeren skal være på internettet.

Windows viser måske en advarsel, fordi programmet ikke er signeret. Tryk på "Flere oplysninger" og derefter "Kør alligevel".

Når programmet er installeret, henter det selv nye versioner, når der er internet. Det virker også uden internet.

## Licenser

Programmet bruger [FFmpeg](https://ffmpeg.org) 8.0, som er udgivet under GPL v3. Det er bygget af [gyan.dev](https://www.gyan.dev/ffmpeg/builds/), og kildekoden ligger på [github.com/FFmpeg/FFmpeg](https://github.com/FFmpeg/FFmpeg/tree/n8.0). Licensteksten følger med i programmets mappe `resources/bin`.

Filen `Tandemfilm-tale-1.bin` er talemodellen, der finder ordet "tillykke" i slutinterviewet. Den bygger på [Whisper](https://github.com/openai/whisper) fra OpenAI og [ONNX Runtime](https://github.com/microsoft/onnxruntime) fra Microsoft, begge under MIT-licensen.
