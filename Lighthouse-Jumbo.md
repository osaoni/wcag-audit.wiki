Lighthouse Jumbo


![Schermafbeelding 2024-10-14 120101](https://github.com/user-attachments/assets/730feaa1-061d-487b-a540-c82366681469)

Slechte dingen:

- Buttons do not have accessable name - Dit maakt het lastig voor screenreaders. Voor screenreaders wordt deze button gewoon als "button" uitgesproken.
- Links do not have a discernible name - Link moet een unieke naam hebben om navigatie makkelijker te maken voor screenreaders.
- Image elements have [alt] attributes that are redundant text - De ALT bij de image is hetzelfde als in de tekst. Voor de screenreaders word dat stukje tekst dus twee keer gelezen. Dit kan verwarrend zijn. 

- Elements use prohibited ARIA attributes - miscommunictaie
- Uses ARIA roles on incompatible elements - is vervelend voor accecibility
(These are opportunities to improve the usage of ARIA in your application which may enhance the experience for users of assistive technology, like a screen reader.)

- Touch targets do not have sufficient size or spacing - Maakt het lastiger om kleine "touch objects" te selecteren als het klein is. 

- Heading elements are not in a sequentially-descending order - ?



Handmatige tests

Test met Keyboard (tab) werkt!
Screenreader doet het niet op mijn laptop :(



