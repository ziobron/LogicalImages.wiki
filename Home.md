# Słownik:
* User Story (US) = wymaganie
* Karteczka = zadanie
* Story Points (SP) = abstrakcyjna miara złożoności zadania. Nie ma żadnego przełożenia na czas potrzebny na zrealizowanie zadania, służy tylko i wyłącznie do porównywania zadań ze sobą (które jest trudniejsze, bardziej złożone).
* Velocity = liczba punktów (SP), które zespół zrealizował w czasie sprintu

# Organizacja pracy
1. Praca poprzez pull requesty
1. Tablica scrumowa
W kolumnie User Stories są wszystkie wymagania posortowane wg kolejności implementacji. Wymagania po kolei są na planningu rozbijane na mniejsze karteczki i estymowane (tylko kilka pierwszych wymagań, nie wszystkie). Te karteczki trafiają do kolumny Backlog. Do kolumny To Do trafiają tylko te zadania, które są zaplanowane na najbliższy sprint (1 tydzień). Robimy screenshot, aby wiedzieć co zobowiązujemy się dostarczyć w ciągu tego sprintu.
1. Po tygodniu rozliczamy się ze zobowiązania, zapisujemy ile zadań zrobiliśmy i na ile one były szacowane. Robimy statystyki naszej pracy - liczymy velocity. Rozbijamy kolejne wymagania na karteczki i planujemy co weźmiemy na kolejny sprint. Historia się powtarza :)
1. Jeśli gdzieś zauważysz błąd to wystaw Issue. Jest specjalna formatka odnośnie tego co wypadałoby napisać, ale nie będziemy bardzo mocno się tego trzymać, bo na pewno większość błędów będzie łatwa do zreprodukowania.
1. Priorytety:
    1. Komentowanie pull requestów
    1. Issues
    1. Codacy issues
    1. Refaktoring
    1. Nowe zadania
    Po zrobieniu karteczki zanim weźmiesz jakąkolwiek inną to musisz obowiązkowo zobaczyć czy są jakieś pull requesty czekające na skomentowanie. Musisz napisać swoje uwagi, a jeśli ich nie masz to komentujesz, że wszystko jest ok. Jeśli nie masz juz pull requestów do skomentowania to sprawdzasz, czy nie można poprawić jakości kodu. Gdy zauważysz gdzieś błąd albo czegoś brakuje to zgłaszasz Issue. Następnie możesz przypisać sobie jakieś Issue (z Codacy również). Jeśli uważasz, że któryś kawałek kodu można zrefaktorować to zajmujesz się takim refaktorem uprzednio tworząc na niego zadanie wyestymowane na 0 SP. Jeśli stwierdzisz, że cały projekt jest zrozumiałi i czytelny to dopiero wtedy możesz wziąć następną karteczkę z oficjalnych wymagań. Nie dopuszczamy możliwości, że od jednej osoby będzie kilka pull requestów związanych z zadaniami z karteczek czekających na zatwierdzenie.
1. UWAGA: Pull requesty wymagają sprawdzenia przeze mnie :) i dopiero gdy dam zielone światło to można robić merge'a.