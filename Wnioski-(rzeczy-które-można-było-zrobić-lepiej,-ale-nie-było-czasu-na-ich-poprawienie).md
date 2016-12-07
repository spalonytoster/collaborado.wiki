# Sidebar:

### Routing
Po wprowadzeniu routingu okazało się, że powstał mały bottleneck. Animacja buttona zaczęła klatkować ponieważ rozpoczęło się przejście do innego state-a wewnątrz Angulara. Trzeba było zrobić mały timeout (ok. 0,5s) tak aby animacja była płynna i zdążyła się zakończyć - w ten sposób ratujemy UX, ale aplikacja przez 0,5s nic nie robi! Na dodatek po przejściu do innego state-a i tak musi się odświeżyć dokument - nie jest pobierany plik html natomiast Angular musi przebudować całą strukturę DOM co jest bardzo kosztowne i tym bardziej kosztowne im bardziej złożony jest nasz UI oraz logika po stronie klienta).

Wynikiem czegoś takiego jest widoczne odświeżenie elementów na stronie (coś znika na ułamek sekundy, coś zmienia swoją pozycję itp.), a dla takiej operacji jak zmiana kanału, która jest bardzo podstawowa jest to niedopuszczalne i nie przeszłoby w warunkach produkcyjnych.

#### Rozwiązanie:

Odczytywanie wybranej grupy/kanału z adresu URL powinno być opcjonalne. W takim wypadku chcielibyśmy, żeby zmiana zmiana grupy/kanału poprzez kliknięcie w przycisk nie powodowała przejścia do stanu, natomiast wprowadzenie adresu URL w postaci `/group/<nazwa-grupy>/<nazwa-channelu>` spowodowałoby odpowiednie zaczytanie danych.