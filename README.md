# whisper-small-czesci

Model rozpoznawania mowy Whisper small (OpenAI) w formacie CTranslate2 (faster-whisper, konwersja Systran, repozytorium Systran/faster-whisper-small, wersja 536b0662742c02347bc0e980a01041f333bce120).

Plik model.bin jest pocięty na części po 19 MB (model.bin.part00 do model.bin.part25). Po pobraniu sklej je w kolejności numerów:

    cat model.bin.part* > model.bin

Suma kontrolna SHA-256 sklejonego model.bin: 3e305921506d8872816023e4c273e75d2419fb89b24da97b4fe7bce14170d671

Licencja: MIT. Whisper: Copyright (c) 2022 OpenAI. Konwersja do formatu CTranslate2: Systran. Pliki są tu bez zmian, tylko pocięte na części.
