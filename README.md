# Catia Chess

**A chess game you play inside CATIA V5.**
The board, the pieces and even the buttons are CATIA parts. You play by clicking them in the 3D window.

![Playing in CATIA V5](docs/gameplay.gif)

**[⬇ Download the latest version](../../releases/latest)** · Freeware · Windows · CATIA V5 · [Türkçe](#türkçe)

---

| Win | Lose |
|---|---|
| ![Confetti](docs/confetti.gif) | ![Table flip](docs/table-flip.gif) |
| You get confetti | The table goes |

## Features

- Play against the bot (easy, medium, hard) or against a friend on the same computer
- Full chess rules: castling, en passant, promotion, stalemate, threefold repetition, 50-move rule
- Click a piece and the squares it can go to light up
- Undo, play as White or Black, flip the board
- English and Turkish

## Download and play

1. Go to **[Releases](../../releases/latest)** and download `CatiaChess-v1.0.0.zip`.
2. Unzip it anywhere, for example `C:\Games\CatiaChess`. Keep the `sahne` folder next to the exe, the board and pieces are in there.
3. Double-click **`CatiaSatranc.exe`**. If CATIA is not running, the game starts it for you.
4. Wait for the board to appear and make your move.

With CATIA already open it takes about 7 seconds. If CATIA has to start too, about half a minute.

> Windows SmartScreen may warn about an unknown publisher because the exe is not code-signed. Click *More info → Run anyway*.

There is nothing to install. To remove the game, delete the folder.

## How to play

Click your piece, then click a green square. To change your mind, click another piece.

![Panel](docs/panel.png)

| Button | What it does |
|---|---|
| **VS BOT / 2 PLAYERS** | Play against the computer or a friend |
| **EASY / MEDIUM / HARD** | Bot level |
| **WHITE / BLACK** | Your colour |
| **NEW GAME** | Start again. Also puts the table back after a flip |
| **UNDO** | Take back your last move |
| **FLIP BOARD** | See the board from the other side |
| **CAMERA** | Put the view back if you moved it |
| **TÜRKÇE / ENGLISH** | Language |
| **EXIT** | Close the game. CATIA stays open |

When a pawn reaches the last row, the pieces you can choose from appear next to the board. Click the one you want.

The game opens its own document and does not touch your other ones. If you switch to another document it waits for you.

## Requirements

| | Tested with | Notes |
|---|---|---|
| CATIA | **V5 R21, 32-bit** | Other releases and 64-bit CATIA have not been tried. If you try one, let me know. |
| Windows | Windows 11 | Windows 10 should work. |
| Runtime | .NET Framework 4.8 | Comes with Windows 11 and up-to-date Windows 10. |

## If something goes wrong

- **The first start takes a minute or two:** the `sahne` folder is missing or your CATIA could not open it, so the game is modelling everything again. It saves the result, so the next start is fast.
- **It opens a second CATIA:** your CATIA is probably running as administrator. Run the game as administrator too, or start CATIA normally.
- **Clicks do nothing:** make sure the chess document is the active window in CATIA.
- **Something else:** open an [issue](../../issues) and attach `%TEMP%\CatiaSatranc.log`.

---

## Türkçe

CATIA V5'in içinde oynanan bir satranç oyunu. Tahta, taşlar ve düğmeler CATIA parçası, hepsine 3B pencerede tıklayarak oynuyorsun.

**Kurulum**

1. **[Releases](../../releases/latest)** sayfasından `CatiaChess-v1.0.0.zip` dosyasını indir.
2. Bir klasöre çıkar. `sahne` klasörü exe'nin yanında kalsın, tahta ve taşlar onun içinde.
3. **`CatiaSatranc.exe`** dosyasına çift tıkla. CATIA kapalıysa oyun kendisi açar.
4. Oyun İngilizce başlar. Türkçe için sağdaki **TÜRKÇE** düğmesine tıkla.

Windows "bilinmeyen yayıncı" uyarısı verirse *Ek bilgi → Yine de çalıştır* de.

**Nasıl oynanır**

- Taşına tıkla, gidebileceği kareler yeşil yanar. Gitmek istediğin kareye tıkla.
- Bota karşı kolay, orta ya da zor seviyede, istersen de aynı bilgisayarda iki kişi oynayabilirsin.
- **GERİ AL** son hamleyi geri alır, **TAHTAYI ÇEVİR** tahtayı döndürür, **KAMERA** görüntüyü eski yerine getirir.
- Kazanınca konfeti yağar. Kaybedince masa devrilir, **YENİ OYUN** toplar.

CATIA V5 R21 (32 bit) ve Windows 11'de denendi.

---

## Author

**Yunus Mert AŞKIN**, Mechanical Engineer · [LinkedIn](https://www.linkedin.com/in/yunus-mert-a%C5%9Fk%C4%B1n-6b224315b/)

Also see [YamaCS](https://github.com/YamaPrograms/YamaCS), a first-person shooter that runs inside CATIA V5.

## License

**Freeware.** Free to use and to share unmodified, but not to sell, modify or decompile. See [LICENSE.txt](LICENSE.txt).
© 2026 Yunus Mert AŞKIN. All rights reserved.

*CATIA is a registered trademark of Dassault Systèmes. Catia Chess is an independent hobby project and is not affiliated with, endorsed by or sponsored by Dassault Systèmes.*
