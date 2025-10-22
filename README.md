# Udržitelný nákup pixel
Google tag manager integrace pixelu pro projekt [Udržitelný nákup](https://udrzitelny-nakup.cz).

Integrace zajišťuje tracking prokliků a konverzí přicházejících z [Udržitelný nákup](https://udrzitelny-nakup.cz).

## Návod
Pro úspěšnou integraci je třeba vložit tento tag 2x:
1. **Základní** typ tagu který zajišťuje že po příchodu bude informace o prokliku uložena z URL do cookie a localStorage => měl by se spuštět na všech stránkách
2. **Konverzní** typ tagu který zasílá informace o konverzi - více informací níže => měl by se spouštět jen na stránce kde je objednávka potvrzena (nejčastěji děkovací stránka tzv. Thankyou page)

### Základní tag
Tento tag má na starosti že po příchodu z [katalogu](https://udrzitelny-nakup.cz) se data z URL adresy uloží do cookie a localStorage prohlížeče. Tyto informace jsou potřeba pro úspěšné zaznamenání konverze.

### Konverzní tag
Tento tag má na starosti zaznamenání konverze. Měl by se spouštět jen a pouze na stránce s potvrzením objednávky. Je na vás co nastavíte jako spuštěč (tzv. trigger), doporučujeme buď použít URL adresu či dataLayer event (nejčastěji `purchase` event).

Pro potřeby tohoto tagu je potřeba zaslat **číslo objednávky**, **hodnotu objednávky** a **měnu objednávky**. Tag je nastaven tak aby šlo data vložit z 2 možných zdrojů.

#### Zdroj dataLayer
Pokud zatím nemáte údaje o objednávce uložené do proměnné v GTM, lze použít tento zdroj a pomocí **dot notation** napsat kde v `dataLayer` se hodnota nachází.

##### Příklad:
Číslo objednávky zasílá váš eshopový systém do dataLayer takto:
```js
// Push purchase event into dataLayer in a common e‑commerce shape
window.dataLayer.push({
    event: 'purchase',
    ecommerce: {
        transaction_id: orderId,
        value: total,
        currency: currency
    }
});
```

Poté pro číslo objednávky můžete použít cestu: `ecommerce.transaction_id`.

#### Zdroj GTM
Pokud máte již data o objednávce uložené v Google tag manageru (GTM) v nějáké z proměnných (v záložce `Proměnné`/`Variables`) lze využít těchto proměnných.

##### Příklad:
V GTM máte uložené číslo objednávky v proměnné s názvem `OrderId`. 

Poté pro číslo objednávky můžete použít proměnnou: `{{OrderId}}` - lze buď zapsat manuálně (nezapomeňte na `{{` a `}}` okolo názvu proměnné) či vybrat v GTM pomocí tlačítka u daného "chlívečku" (lego kostička).