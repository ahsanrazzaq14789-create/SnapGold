# Snap Gold Android App

Snap Gold is an offline-first jewellery management Android app with:
- Gold Buy: jewellery weight, stone deduction in grams, per-tola/per-masha/fixed cut, 24K rate per tola or gram, net weight and value, saved purchase slips.
- Cash Book: income/expense entries with date, person, details, edit and delete.
- Stock: Gold/Silver inventory, item photo, per-piece weight, quantity, totals, edit/delete.
- Converter: grams ↔ tola/masha/ratti/point.
- Calculator: traditional-weight addition/subtraction and karat purity calculator.
- Backup: export/import JSON.

## Open in Android Studio
1. Open this folder in Android Studio.
2. Allow Gradle sync (Android Gradle Plugin 8.7.3, Kotlin 2.0.21; compile SDK 35).
3. Connect an Android phone with USB debugging or create an emulator.
4. Select Run > Run 'app'.

## Important notes
- The app stores records locally in the WebView's app storage. Use Export backup regularly.
- The automatic rate button estimates 24K spot gold from international XAU/USD and USD/PKR feeds. It is **not a guaranteed Pakistan Sarafa quote**; local premiums/taxes/spreads may differ. Always verify and edit the rate against your market before relying on the valuation.
- Stone weight is entered in grams. Gold rate can be entered per tola or per gram.
- Tola standard used: 11.6638 g; 1 tola = 12 masha; 1 masha = 8 ratti; 1 ratti = 10 points.
