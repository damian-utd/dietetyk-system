**DATABASE TABLES MODELS:**

*USERS* — podstawowe informacje o koncie użytkownika
- id - integer, not null
- email - char(100), not null
- password_hash - char(255), not null
- role - char(30), not null, do wyboru z ('dietetyk', 'pacjent', 'admin')
- created_at - timestamp without time zone

*DIETICIANS* — profil dietetyka powiązany z kontem użytkownika (1:1 z users)
- id - integer, not null
- user_id - integer, references users(id) on delete cascade, not null
- full_name - char(100)
- specialization - char(100)

*PATIENTS* — dane pacjenta przypisanego do dietetyka
- id - integer, not null
- dietician_id - integer, references dieticians(id) on delete set null
- first_name - char(50), not null
- last_name - char(50), not null
- age - integer
- sex - char(10)  -- np. 'mężczyzna', 'kobieta'
- weight - numeric(5,2)  -- w kg
- height - numeric(5,2)  -- w cm
- activity_level - char(50)  -- np. 'niska', 'średnia', 'wysoka'
- goal - char(50), not null, check: ('Redukcja masy ciała', 'Utrzymanie masy ciała', 'Zwiększenie masy ciała', 'Budowa masy mięśniowej', 'Poprawa nawyków żywieniowych', 'Poprawa wyników zdrowotnych')
- conditions - text  -- schorzenia, nietolerancje, alergie
- created_at - timestamp without time zone

*PATIENT_PROGRESS* — historia pomiarów postępów pacjenta (waga)
- id - integer, not null
- patient_id - integer, references patients(id) on delete cascade, not null
- new_weight - numeric(5,2), not null  -- w kg
- created_at - timestamp without time zone

*DIET_PLANS* — plan żywieniowy stworzony przez dietetyka
- id - integer, not null
- dietician_id - integer, references dieticians(id) on delete cascade, not null
- title - char(100), not null
- description - text
- created_at - timestamp without time zone

*DIET_DAYS* — pojedynczy dzień w planie żywieniowym
- id - integer, not null
- diet_plan_id - integer, references diet_plans(id) on delete cascade, not null
- day_number - integer, not null  -- np. 1, 2, 3...
- date - date  -- opcjonalna konkretna data

*PATIENT_DIET_PLAN* — relacja wiele-do-wielu (pacjent ↔ plan)
- patient_id - integer, references patients(id) on delete cascade, part of primary key
- diet_plan_id - integer, references diet_plans(id) on delete cascade, part of primary key

*MEALS* — posiłek w ramach konkretnego dnia planu
- id - integer, not null
- diet_day_id - integer, references diet_days(id) on delete cascade, not null
- name - char(50), not null  -- np. 'śniadanie', 'obiad', 'kolacja'
- order_number - integer  -- kolejność w dniu
- notes - text  -- np. 'zjeść w ciągu 30 minut po treningu'

*MEAL_PRODUCTS* — produkt w posiłku (snapshot wartości odżywczych z USDA)
- id - integer, not null
- meal_id - integer, references meals(id) on delete cascade, not null
- fdc_id - integer, not null  -- ID z USDA FoodData Central
- name - text, not null
- quantity - numeric(6,2)  -- np. 120.5
- unit - char(20)  -- np. 'g', 'ml', 'szt'
- energy - numeric(10,4), not null  -- kcal
- protein - numeric(10,4), not null  -- g
- carbs - numeric(10,4), not null  -- g
- fats - numeric(10,4), not null  -- g

*DIETICIAN_NOTES* — notatki dietetyka dotyczące pacjenta
- id - integer, not null
- dietician_id - integer, references dieticians(id) on delete cascade, not null
- patient_id - integer, references patients(id) on delete cascade, not null
- note - text, not null
- created_at - timestamp without time zone

---

**Indeksy (dla wydajności):**
- idx_patients_dietician_id ON patients(dietician_id)
- idx_plans_dietician_id ON diet_plans(dietician_id)
- idx_meal_products_meal_id ON meal_products(meal_id)
- idx_notes_patient_id ON dietician_notes(patient_id)
- idx_days_plan_id ON diet_days(diet_plan_id)
- idx_meals_day_id ON meals(diet_day_id)
- idx_progress_patient_id ON patient_progress(patient_id)

**Uwagi ważne dla bezpieczeństwa i własności:**
- Prawie wszystkie zasoby (patients, diet_plans, dietician_notes) są bezpośrednio powiązane z `dietician_id`.
- `patient_progress` dziedziczy własność przez `patient_id → patients.dietician_id`.
- `diet_days`, `meals`, `meal_products` dziedziczą własność przez plan.
- `patient_diet_plan` — dostęp tylko jeśli dietetyk jest właścicielem zarówno pacjenta jak i planu (sprawdzane w kodzie).
- Nigdy nie ufaj `patient_id`, `plan_id` itp. przychodzącym z klienta — zawsze weryfikuj przez `resourceAuthorization.js` (JOIN z dieticians.user_id).

**Timezone:** baza ustawiona na 'Europe/Warsaw'.