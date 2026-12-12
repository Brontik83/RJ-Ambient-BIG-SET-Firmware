# RJ Ambient BIG SET – firmware

Aktuální vydání: **V1.3.4 PRO**.

- [Stáhnout ZIP](https://github.com/Brontik83/RJ-Ambient-BIG-SET-Firmware/releases/download/v1.3.4/RJ_IVECO_BIG_SET_1.3.4_PRO.zip)
- [Podepsaný BIN pro ruční aktualizaci](https://github.com/Brontik83/RJ-Ambient-BIG-SET-Firmware/releases/download/v1.3.4/RJ_AMBIENT_IVECO_28LED_HW1_V1.3.4_SIGNED.bin)
- [Popis vydání](https://github.com/Brontik83/RJ-Ambient-BIG-SET-Firmware/releases/tag/v1.3.4)

V1.3.4 doplňuje čistý start Wi-Fi, nejvýše tři startovní pokusy a kontrolu AP každých 5 sekund. Při chybě stavu SDK se obnoví rádio, web a komunikace s raky. Před plánovaným restartem se ukončí síťové služby a Wi-Fi. Obnova neprobíhá během OTA ani kvůli nepřítomnosti telefonu či internetu a nemaže nastavení. Zachováno skloňování položek z 1.3.3 a aktualizační postup z 1.3.2, koník s 23 LED a RAK 1.3.0.

Na domácí Wi-Fi s internetem zůstaňte připojeni. Pokud síť zařízení internet nemá, ponechte Nastavení otevřené v běžném prohlížeči, použijte LTE pro kontrolu a stažení a před nahráním se vraťte na původní Wi-Fi zařízení. Vyčkejte na potvrzení uložení souboru. Aktualizace se instaluje až na povel uživatele.

Pro ruční aktualizaci vyberte soubor končící `SIGNED.bin`. `USB.bin` slouží pouze pro nahrání přes USB. ZIP obsahuje oba BIN soubory, manifest a návod.

Profil: `RJ_AMBIENT_IVECO_28LED_HW1`. Určeno pro **BIG SET (IVECO, koník, miska a řídicí jednotka raků)**. Nepoužívat pro původní samostatný nápis IVECO. Piny, EEPROM a podpisový klíč zůstávají kompatibilní s BIG SET 1.3.2.

Ověřeno sestavení pro ESP8266 D1 mini / Core 3.1.2, RSA-2048/SHA-256 podpis, všechny počty 0–10, syntaxe 15 skriptů a 19 scénářů aktualizace. Zveřejněné BIN soubory byly staženy a porovnány s manifestem. Fyzický test nové verze ještě neproběhl.

Přesná příčina hlášeného výpadku není potvrzená. Kontrola AP ověřuje stav hlášený SDK, nikoli fyzické vysílání. Nové chování rádia ještě vyžaduje test na skutečném zařízení; 19 scénářů se týká aktualizačního rozhraní. Diagnostika `/device/ready` obsahuje `ap_ready`, `ap_recoveries`, `uptime_ms` a `free_heap`. Návod čeká na další revizi.

Zdrojové kódy jsou v soukromém repozitáři. Soukromé podpisové klíče nejsou součástí veřejné distribuce.
