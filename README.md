# LuxeCart — Categories (Member 3)

The Categories feature for the LuxeCart graduation project: browse the catalog by
department, search it, and open any category's products.

Built on the previous Categories implementation (same architecture, same API, same
states) and re-skinned to the team's **Stitch design system**
(`docs/design/luxecart_design_system.md`). No other member's code was touched.

---

## 1. Run it standalone

```bash
flutter pub get
flutter analyze      # No issues found
flutter test         # 44 tests
flutter run -d chrome
```

`flutter build apk` needs the Android SDK; if it is missing, `flutter build web
--release` is the equivalent build check and is what the screenshots in
`docs/screenshots/` were taken from.

## 2. What is inside

```
lib/
  main.dart                     composition root (standalone only)
  app.dart                      standalone MaterialApp (standalone only)
  core/
    constants/api_constants.dart
    errors/api_exception.dart
    network/api_client.dart
    theme/app_colors.dart       LuxeCart colour tokens (from the design system)
    theme/app_typography.dart   Playfair + Afacad Flux type scale
    theme/app_theme.dart        the one ThemeData (replace with the team's)
    utils/formatters.dart
    widgets/app_loader.dart, empty_view.dart, error_view.dart, star_rating.dart
  features/categories/
    cubit/                      categories, category_products, category_search
    data/datasources/           remote data source (DummyJSON)
    data/models/                category, product, category_index, department
    data/repositories/          repository interface + implementation
    presentation/screens/       categories_screen, category_products_screen
    presentation/widgets/       search field, department card, featured houses,
                                category chips, product card, section header,
                                bottom nav, style helpers
assets/fonts/                   Playfair Display + Afacad Flux (SIL OFL, licences included)
docs/design/                    the team's Stitch design system + original zip
docs/screenshots/               real screenshots of the built app
```

### Standalone-only vs reusable

| File | Where it belongs |
| --- | --- |
| `lib/main.dart`, `lib/app.dart` | **standalone only** — the team's `App`/router replaces them |
| `lib/core/theme/*` | replace with the team's shared theme, or move these tokens into it |
| `lib/core/network`, `core/errors`, `core/constants` | reusable; drop into the team's `core/` |
| `lib/features/categories/**` | the feature itself — copy as-is |
| `assets/fonts/*` | declare in the team's `pubspec.yaml` (same block as below) |
| `test/*` | the feature's tests — copy as-is |

## 3. Design tokens used (from the Stitch file, not invented)

| Token | Value | Used for |
| --- | --- | --- |
| Midnight Navy | `#10203A` | headers, primary buttons, active nav, prices |
| Warm Cream | `#FDF9F3` | page background |
| Champagne Gold | `#C8A24A` | eyebrows, star ratings, accents |
| Gold soft / container | `#FFEFD3` / `#FFD577` | chips, badges |
| Dark Umber | `#5D411F` | secondary accents |
| Success / Error | `#1B6B45` / `#BA1A1A` | states |
| Border | `#C5C6CE` | 1px hairlines |
| Surfaces | `#FFFFFF`, `#F7F3ED`, `#F1EDE7`, `#EBE8E2` | cards and quiet blocks |
| Text | `#1C1C18` / `#44474D` | primary / secondary |
| Radius | 12 / 16 / 20 / pill | cards, banners, search, chips |
| Spacing | 4px grid, 16px margins, 68px nav | layout |

Typography: **Playfair Display** for headings (28/24/20), **Afacad Flux** for UI
copy (12–16), both bundled under `assets/fonts/` with their OFL licences.

## 4. API

| Call | Endpoint |
| --- | --- |
| categories | `GET /products/categories` |
| products of a category | `GET /products/category/{slug}?limit=0` |
| whole catalog | `GET /products?limit=0` |
| catalog index (covers + counts) | `GET /products?limit=0&select=category,thumbnail` |
| search | `GET /products/search?q={query}&limit=0` |

**Product counts are real.** The screen makes one index request and counts the
products per category client-side; a department's count is the sum of its
categories. Nothing is hardcoded. If that request fails the cards simply show no
count.

**Departments.** DummyJSON has no department endpoint, so the five LuxeCart
departments are a named grouping of real categories in
`data/models/department.dart` (`DepartmentCatalog`). All 24 API categories stay
reachable in the "All Categories" list, including the ones outside the five
departments (`motorcycle`, `vehicle`, `sports-accessories`). A department opens in
one request (the catalog is fetched once and filtered by the department's slugs),
never one request per category.

**Featured Houses is editorial content only.** Meridian Horology and Atelier
Milano are fictional houses from the design reference. They are not API brands,
they have no products, and the code says so (`presentation/widgets/featured_houses.dart`)
and so does a footnote under the rail on the screen. Tapping one opens a real
category (watches, bags) so the card still leads somewhere honest.

## 5. States

Every request has loading, success, empty and error states. Error states show the
message from `ApiException` and a **Try again** button that re-runs the same call.
Switching categories quickly cannot leave an old response on screen
(`_requestId` guard in `CategoryProductsCubit`); search does the same.

## 6. Integrate into the team app

1. **Copy the feature**
   ```bash
   cp -r lib/features/categories  <team_app>/lib/features/
   cp -r lib/core/{network,errors,constants,utils,widgets,theme}  <team_app>/lib/core/   # merge, do not overwrite
   cp -r test/*  <team_app>/test/
   cp -r assets/fonts  <team_app>/assets/
   ```
   If the team already has `core/network` or a theme, keep theirs and only bring
   over the parts you are missing. `core/theme/app_colors.dart` and
   `app_typography.dart` are the only files that carry the LuxeCart tokens.

2. **pubspec.yaml** — dependencies used by the feature:
   ```yaml
   dependencies:
     flutter_bloc: ^9.1.0
     http: ^1.0.0
   ```
   plus the fonts block:
   ```yaml
   flutter:
     fonts:
       - family: PlayfairDisplay
         fonts:
           - asset: assets/fonts/PlayfairDisplay-400.ttf
             weight: 400
           - asset: assets/fonts/PlayfairDisplay-600.ttf
             weight: 600
           - asset: assets/fonts/PlayfairDisplay-700.ttf
             weight: 700
       - family: AfacadFlux
         fonts:
           - asset: assets/fonts/AfacadFlux-400.ttf
             weight: 400
           - asset: assets/fonts/AfacadFlux-500.ttf
             weight: 500
           - asset: assets/fonts/AfacadFlux-600.ttf
             weight: 600
           - asset: assets/fonts/AfacadFlux-700.ttf
             weight: 700
   ```

3. **Providers** — put these where the app builds its dependencies (Member 1's
   `main.dart` already has a `RepositoryProvider` for `AuthRepository`):
   ```dart
   RepositoryProvider(create: (_) => CategoriesRepositoryImpl(
     CategoriesRemoteDataSourceImpl(ApiClient()),
   )),
   BlocProvider(create: (context) =>
     CategoriesCubit(context.read<CategoriesRepository>())..loadCategories()),
   BlocProvider(create: (context) =>
     CategorySearchCubit(context.read<CategoriesRepository>())),
   ```

4. **Route** — point the Categories tab at the screen:
   ```dart
   CategoriesScreen()
   ```
   `CategoriesScreen` has its own `AppBottomNav` **for the standalone build only**.
   When the team app provides the shared bottom navigation, delete
   `bottomNavigationBar: const AppBottomNav()` from `categories_screen.dart`
   (one line) and let the shell own it.

5. **Shared theme** — if Member 1 keeps `colorSchemeSeed: Color(0xFF0B6E69)`,
   either swap the seed for `AppColors.primary` (`#10203A`) or wrap the
   Categories route in `Theme(data: AppTheme.light(), child: ...)`. The screen
   never hardcodes a colour outside `core/theme`.

6. **Do not** copy `main.dart`/`app.dart` into the team app, and do not replace
   the team's `MaterialApp`.

## 7. Tests

```bash
flutter test     # 44 tests, all passing
```
- `test/models_test.dart` — model parsing, fallbacks, discount maths.
- `test/datasource_test.dart` — endpoints, query params, index counting, error mapping.
- `test/cubits_test.dart` — cubit states, retry, stale-response guards, department loading.
- `test/departments_test.dart` — the five departments, no duplicate slugs, real counts.
- `test/screens_test.dart` — the screen in loading / loaded / empty / error, search, product list.

## 8. Known limits

- Product taps are display-only: the details screen belongs to Member 4.
- Home / Cart / Profile tabs in the standalone bottom nav show a "belongs to
  another team member" message instead of pretending to work.
- `flutter build apk` was not run (no Android SDK here); `flutter build web
  --release` and the widget tests are the build evidence.
- The Stitch zip contains only `luxecart_design_system.md`; the
  `components/*.html` sticker sheets it references are not in the file, so the
  components were built from the token table, not from generated component code.
