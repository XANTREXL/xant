# xant
Wspólne paczki modów dla ekipy. 
# ⚡ XANT – Modpack

Instrukcja zarządzania paczką Minecraft XANT za pomocą Packwiz.

## 📁 Lokalizacje

| Element | Ścieżka |
|---|---|
| Repozytorium | `E:\Github\Xant\xant` |
| Packwiz | `E:\packwiz\packwiz.exe` |
| Folder serwera | `E:\Github\Xant-serwer` |
| Mody serwera | `E:\Github\Xant-serwer\mods` |

## 🧩 Dodawanie modów

Otwórz CMD w folderze repozytorium:

```cmd
cd /d E:\Github\Xant\xant
```

Dodaj moda z Modrinth:

```cmd
E:\packwiz\packwiz.exe modrinth add NAZWA_MODA
```

Przykład:

```cmd
E:\packwiz\packwiz.exe modrinth add sodium
```

## 🗑️ Usuwanie modów

```cmd
E:\packwiz\packwiz.exe remove NAZWA_MODA
```

## 🔄 Aktualizacja modów

Aktualizacja wszystkich:

```cmd
E:\packwiz\packwiz.exe update --all
```

Aktualizacja wybranego moda:

```cmd
E:\packwiz\packwiz.exe update NAZWA_MODA
```

Lista modów:

```cmd
E:\packwiz\packwiz.exe list
```

Odświeżenie indeksu:

```cmd
E:\packwiz\packwiz.exe refresh
```

## 📤 Aktualizacja repozytorium GitHub

Po zmianach w paczce wykonaj:

```cmd
git add .
git commit -m "Aktualizacja modpacka"
git push
```

Repozytorium: https://github.com/XANTREXL/xant

## 🖥️ Aktualizacja modów serwera

W folderze:

`E:\Github\Xant-serwer`

znajduje się plik `aktualizacja.bat`.

Aby zaktualizować serwer:

1. Zatrzymaj serwer Minecraft.
2. Uruchom `aktualizacja.bat`.
3. Poczekaj na zakończenie aktualizacji.
4. Uruchom serwer ponownie.

Skrypt automatycznie:
- Tworzy kopię zapasową folderu `mods`.
- Pobiera aktualne mody z GitHuba.
- Pomija mody przeznaczone wyłącznie dla klienta, np. Sodium.

## 📦 Ręczne pobieranie modów na serwer

Jeśli chcesz uruchomić instalator ręcznie:

```cmd
cd /d E:\Github\Xant-serwer
java -jar packwiz-installer-bootstrap.jar -g -s server https://raw.githubusercontent.com/XANTREXL/xant/main/pack.toml
```

## ⚙️ Najważniejsze informacje

- **Packwiz** – zarządza modami i konfiguracją paczki.
- **GitHub** – przechowuje aktualną wersję modpacka.
- **aktualizacja.bat** – automatycznie aktualizuje mody serwera.
- **Kopia zapasowa** – zabezpiecza poprzedni folder `mods`.

---

**XLECHU | XANT Modpack**
