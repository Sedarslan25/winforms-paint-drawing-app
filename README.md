# Çizim Atölyesi

**C# Windows Forms ile fırça, renk seçimi, silgi, geri alma ve görsel kaydetme araçları sunan masaüstü çizim uygulaması.**

Boş bir tuvalde çizime başlayabilir veya mevcut bir görseli açıp üzerine işaretler ekleyebilirsiniz.

## Örnek kullanım

Bir görsel açın ve iki farklı fırça kalınlığıyla çizgi çizin. Son işlemi geri alarak sonucu kontrol edin. Orijinali korumak için çalışmayı farklı bir dosya adıyla kaydedin.

## Çalıştırma

Visual Studio’da .NET masaüstü geliştirme bileşeniyle `WindowsFormsApp1.sln` dosyasını açın. Proje .NET Framework 4.7.2 kullanır. Eski kaynak biçimi için System.Resources.Extensions bağımlılığı gerekebilir. Yeni derleme doğrulanmamıştır.

<details>
<summary>Teknik ayrıntılar ve kurulum notları</summary>

## Features

- Draw on a white canvas with selectable brush sizes
- Choose a custom brush color
- Eraser, clear-canvas, and undo actions
- Open PNG, JPG, and BMP images as a canvas
- Save drawings explicitly as PNG, JPG, or BMP

## Run locally

1. Open `WindowsFormsApp1.sln` with Visual Studio on Windows.
2. Install the **.NET desktop development** workload if it is not already installed.
3. Build and run the `WindowsFormsApp1` project.

## Technical notes

- Target framework: .NET Framework 4.7.2
- UI technology: Windows Forms
- The portfolio version excludes Visual Studio caches and compiled binaries.

</details>
