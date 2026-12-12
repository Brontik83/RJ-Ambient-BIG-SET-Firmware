# RJ Ambient BIG SET – firmware

Aktuální vydání: **V1.3.3 PRO**.

- [Stáhnout ZIP](https://github.com/Brontik83/RJ-Ambient-BIG-SET-Firmware/releases/download/v1.3.3/RJ_IVECO_BIG_SET_1.3.3_PRO.zip)
- [Podepsaný BIN pro ruční aktualizaci](https://github.com/Brontik83/RJ-Ambient-BIG-SET-Firmware/releases/download/v1.3.3/RJ_AMBIENT_IVECO_28LED_HW1_V1.3.3_SIGNED.bin)
- [Popis vydání](https://github.com/Brontik83/RJ-Ambient-BIG-SET-Firmware/releases/tag/v1.3.3)

V1.3.3 opravuje české počítání položek v přehledu a editorech programů IVECO a koníka: 0 položek, 1 položka, 2–4 položky, 5–10 položek. Zachovává opravy aktualizace přes telefon z 1.3.2, koníka s 23 LED a bezdrátové moduly RAK s firmwarem 1.3.0.

Na domácí Wi-Fi s internetem zůstaňte připojeni. Pokud síť zařízení internet nemá, ponechte Nastavení otevřené v běžném prohlížeči, použijte LTE pro kontrolu a stažení a před nahráním se vraťte na původní Wi-Fi zařízení. Vyčkejte na potvrzení uložení souboru. Aktualizace se instaluje až na povel uživatele.

Pro ruční aktualizaci vyberte soubor končící `SIGNED.bin`. `USB.bin` slouží pouze pro nahrání přes USB. ZIP obsahuje oba BIN soubory, manifest a návod.

Profil: `RJ_AMBIENT_IVECO_28LED_HW1`. Určeno pro **BIG SET (IVECO, koník, miska a řídicí jednotka raků)**. Nepoužívat pro původní samostatný nápis IVECO. Piny, EEPROM a podpisový klíč zůstávají kompatibilní s BIG SET 1.3.2.

Ověřeno sestavení pro ESP8266 D1 mini / Core 3.1.2, RSA-2048/SHA-256 podpis, všechny počty 0–10, syntaxe 15 skriptů a 19 scénářů aktualizace. Zveřejněné BIN soubory byly staženy a porovnány s manifestem. Fyzický test nové verze ještě neproběhl.

Vydání neopravuje dosud neurčenou příčinu výpadků po nastavení domácí Wi-Fi. Návod čeká na další revizi.

Zdrojové kódy jsou v soukromém repozitáři. Soukromé podpisové klíče nejsou součástí veřejné distribuce.
