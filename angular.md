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
UT : 
```
import { HumanTitlePipe } from './human-title.pipe';

describe('HumanTitlePipe', () => {
  let pipe: HumanTitlePipe;

  beforeEach(() => {
    pipe = new HumanTitlePipe();
  });

  test('should create the pipe', () => {
    expect(pipe).toBeTruthy();
  });

  test('should return empty string for null or undefined', () => {
    expect(pipe.transform(null as any)).toBe('');
    expect(pipe.transform(undefined as any)).toBe('');
  });

  test('should replace underscores with spaces', () => {
    expect(pipe.transform('user_name')).toBe('User name');
    expect(pipe.transform('last_modified_date')).toBe('Last modified date');
  });

  test('should handle camelCase correctly', () => {
    expect(pipe.transform('firstName')).toBe('First name');
    expect(pipe.transform('lastModifiedDate')).toBe('Last modified date');
  });

  test('should handle PascalCase correctly', () => {
    expect(pipe.transform('UserName')).toBe('User name');
    expect(pipe.transform('HTTPResponseCode')).toBe('HTTP response code');
  });

  test('should handle dashes and mixed cases', () => {
    expect(pipe.transform('user-EmailAddress')).toBe('User email address');
  });

  test('should trim extra spaces and capitalize first letter', () => {
    expect(pipe.transform('  testValue ')).toBe('Test value');
  });
});
```