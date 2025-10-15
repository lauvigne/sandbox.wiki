```
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'humanTitle',
  standalone: true
})
export class HumanTitlePipe implements PipeTransform {
  transform(value: string | null | undefined): string {
    if (!value) return '';

    let result = value
      // Remplace les underscores et tirets par des espaces
      .replace(/[_\-]+/g, ' ')
      // Ajoute un espace avant les majuscules précédées d'une minuscule
      .replace(/([a-z])([A-Z])/g, '$1 $2')
      // Compacte les espaces multiples
      .replace(/\s+/g, ' ')
      .trim();

    // Met la première lettre en majuscule
    return result.charAt(0).toUpperCase() + result.slice(1);
  }
}
```