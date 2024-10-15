https://serifoglu.nl/
# Lighthouse test
![lighthouse](https://github.com/user-attachments/assets/8a61dc72-a944-4e58-8709-72e3f31b338d)

### Buttons do not have an accessible name
`button.nav-trigger.js-nav-trigger`
`button.fbr-toggle`

Buttons moeten altijd een toegankelijke naam hebben. Voor de meeste knoppen zal deze naam hetzelfde zijn als de tekst binnen de knop. Buttons met pictogrammen, kan de toegankelijke naam worden verstrekt via de aria-label. Een goede button ziet er dan zo uit: <`button aria-label="Close" onclick="myDialog.close()">`. Het aria-label wordt gebruikt om een beschrijving of naam toe te voegen aan een button, wanneer die geen duidelijke tekst heeft. In dit geval vertelt de button dat het moet sluiten.

### List items `li `are not contained within `ul`, `ol` or `menu` parent elements
`li.menu-item.menu-item--cart`


Het `<li>` HTML-element wordt gebruikt om een item in een lijst weer te geven. Het moet zich bevinden binnen een parent: een geordende lijst `<ol>`, een ongeordende lijst `<ul>`, of een menu `<menu>`. 

Een goede code met een `<li>` element zou er als volgt uit zien;  
`<ul>`  
   `<li>Neil Armstrong</li>`  
   `<li>Alan Bean</li>`  
`</ul>`

### Heading elements are not in a sequentially-descending order
- `h5`
- `h3`
- `h3`















# Bronnen
- Li-element: https://developer.mozilla.org/en-US/docs/Web/HTML/Element/li
- Aria-label: https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-label
- Button accessibility: https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-label



































