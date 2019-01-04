> As part of creating a component, what should I consider?

1. **Accessibility:** font sizes, color contrast, alt-text - how would a screen reader process your component? Does your component have the same meaning to a color blind person?
2. **Localization:** translations, right-to-left support, non-latin scripts, timezones, date-time-formats.
3. **Mobile support:** how does it work on a phone or tablet? How does this work with touch events?
4. **Aside support:** how does this work when contained within an aside?
5. **Documentation:** technical documentation on how to use the component, as well as stylistic documentation on acceptable / unacceptable design patterns for use of said component.
6. **Error handling:** what happens when something goes wrong? Clear and consistent error handling.
7. **Icon consistency:** make sure we're not using two icons with different meanings across the library.
8. **Keyboard support:** how might a power user interact with your component?
