# Nastavení A/B testů pro popisky produktů v Pobo Page Builder

Chceme-li spustit A/B test, který má za cíl určit vliv na obrat, CTR a další ukazatele, je potřeba následující:

1. Přidáme do Google Optimize (https://optimize.google.com) svůj e-shop (ev. nasdílíme info@pobo.cz)
2. Vytvoříme experiment (50/50), nastavíme cíle a nastavíme 
3. Variantu, kterou vytvoříme bude vždy obsahovat původní popisky
4. Do JavaScript kód vložíme následující


```javascript
setTimeout(function () {
	document.dispatchEvent(new CustomEvent("pobo:abtest:product"));
}, 500);
```
 
