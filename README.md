# csl-xamk
xamkin viittaustyyli zoteroon

tällä hetkellä tuetut lähdetyypit: artikkeli tiedejulkaisussa, konferenssijulkaisu, verkkosivu, oppari/gradu/väikkäri, kirja, laki

zoteron käyttöä kannattaa harjotella ennen opparia, siinä on paljon 'ominaisuuksia'

- KAIKKI MANUAALISET MUOKKAUKSET KATOAA KUN ZOTERON KENTÄT PÄIVITTYY
  - tee kaikki metatieto muokkaukset zoterossa
  - jos generoituja tietoja (asettelua yms) tarvii muuttaa, sano niin muokkaan pohjaa
- "item type"ä voi muuttaa ite! klikkaa tyyppiä ja valitse valikosta paremmin sopiva, se hakee uudet metatiedot kyseiselle tyypille
- dokumenttityyppi arvataan seulalla, ilmottele jos tulee ihan vääriä niin keksitää uusia ehtoja
- metatiedot tulee täysin sattumanvarasesti, tarkista aina ja täytä mahdollisimman paljon käsin kun lisäät juttuja zoteroon (harmittaa vähemmän korjata heti kun myöhemmin)
- CSL ei tunnista URNia, vaan DOI ja URL, jos URN löytyy niin laita kohtaan URL. koska koulu tuntuu suosivan ihan kokonaisia linkkejä, ni muista se https:// eteen, DOI täydentyy automaattisesti eli voi alkaa sillä numerosarjalla (ja siksi URN ei voi mennä samaan lootaan)
- jos "kirjottajaksi" tulee julkasija ja haluat käyttää lyhyttä muotoa (esim WHO) viitteessä, laita lyhyt muoto kohtaan 'author' ja pitkä muoto (World Health Organization) kohtaan 'publisher'
- opparit/väikkärit yms item type: thesis, laita 'tiedekunta' kohtaan place. ei ole meijän systeemille tehty tämä. väikkärin julkasusarja yms kohtaan 'series' ja 'series nro' jos tarvii
- extra-kenttässä (suomeksi kai 'ylim' tms) voi tehdä uusia määreitä. nyt ekirja/fyys.kirja erotus toimii niin, että valitsee tyypiksi kirja ja sit kirjottaa sinne extra-kenttään "type: ebook" tai ekirja, niin sit se antaa myös e-lähteiden tarvimat tiedot

tämä on kaukana valmiista, ilmota aina kun joku puuttuu tai on väärin. tarkista aina mitä se tuuttasi ulos!
Jos/kun löytyy korjattavaa tai lisättävää niin tee issue, pysyy homma ehkä jotenki hanskassa

[CSL docs](https://docs.citationstyles.org/en/stable/index.html)   
[Visual CSL Editor](https://editor.citationstyles.org/visualEditor/)   
zotero - cls mappings [1](https://aurimasv.github.io/z2csl/typeMap.xml) [2](https://z2c.netlify.app/itemType#artwork) [3](https://rawcdn.githack.com/POBrien333/zot2csl/1ebc3b5199b4e256d86b8feaa068a51d710f9e88/zot2csl_html/zotero_schema_output.html#statute) [4](https://github.com/southbam/CSL-to-Zotero-Mapping/tree/main) (samoja, josko joku olis vielä olemassa kun tarvii)
