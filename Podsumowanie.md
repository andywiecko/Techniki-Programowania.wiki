# Podsumowanie

- [Podsumowanie](#podsumowanie)
  - [Start i pętla gry](#start-i-p%c4%99tla-gry)
  - [Sprawdzanie wygranej](#sprawdzanie-wygranej)
  - [Iteracja po polach](#iteracja-po-polach)
  - [Minimax](#minimax)
  - [Co można zrobić więcej](#co-mo%c5%bcna-zrobi%c4%87-wi%c4%99cej)

W repozytorium [**TicTacToeDemo**](https://github.com/andywiecko/TicTacToeDemo) można znaleźć przykładowe rozwiązanie problemu z [listy 3](https://andywiecko.github.io/teaching/ProgrammingTechniques/tp_l03.pdf).
W rozwiązaniu zaprezentowano program realizujący grę w kółko i krzyżyk z wykorzystaniem materiału zaprezentowanego w tym kursie.
Gra zawiera kilka trybów rozgrywki:

- gracz kontra gracz,
- gracz kontra komputer (algorytm [minimax](https://en.wikipedia.org/wiki/Minimax)),
- komputer kontra komputer

Wymienimy tutaj ciekawsze fragmenty programu.

## Start i pętla gry

Główną klasą programu jest klasa [`TicTacToe`](https://github.com/andywiecko/TicTacToeDemo/blob/master/src/TicTacToe.hpp).
Klasa posiada dwie funkcje:

- `void Start()`: rozpoczęcie gry;
- `void GameLoop()`: główna pętla gry.

Rozpoczęcie gry:

```c++
void TicTacToe::Start()
{
    Console::Clear();       //  czyścimy ekran
    menu.Menu();            //  wyświetlamy menu gry
    while (not menu.Exit()) // tak długo jak nie wyjdziemy z menu
    {
        GameLoop();         // uruchamiamy pętlę gry
        menu.Menu();        // po pełnej pętli gry powrót do menu
    }
}
```

Pętla gry:

```c++
void TicTacToe::GameLoop()
{
    while (not GameOver::HasFinished(map)) // tak długo aż mapa nie zostanie zakończona (wygrana lub remis)
    {
        for (auto &player : gameController.players) // dla każdego gracza
        {
            MapViewer::View(map); // wyświetl planszę
            player->Move(map); // gracz wykonuje ruch
            if (GameOver::HasFinished(map, player)) // jeśli gra się zakończyła wyświetl wynik
                break; // ...i wyjdź z pętli
        }
    }
    map.Clear(); // wyczyść pola planszy
}
```

Zwróć uwagę na to, że w pętli zmienna `player` to tak naprawdę wskaźnik na `IPlayer`, czyli to jest interfejs.
W programie napisane zostały dwie implementacje tego interfejsu

- `class Human : virtual public IPlayer` ruch wykonywany przez gracza (człowiek);
- `class Computer : virtual public IPlayer` ruch wykonywany przez komputer.

Tym sposobem mamy oddzieloną logikę i mechanikę gry od implementacji poszczególnych graczy i trybów gry.

## Sprawdzanie wygranej

W programie bezpośrednio oddzielono postać rozwiązań (ustawienie znaczków reprezentujących wygraną) od sprawdzania czy takie rozwiązanie wystąpiło na planszy.

Klasa `GameMap` posiada statyczny element `static const std::vector<Pairs> victoryConditions;`, gdzie `Pairs` zostało zdefiniowane za pomocą następujących `using`ów

```c++
using Pair = std::array<int, 2>;
using Pairs = std::vector<Pair>;
```

Wektor `vicotryConditions` przechowuje współrzędne pól reprezentujących wygraną, przykład:

```nolang
X | _ | _
_ | X | _
_ | _ | X
```

Takie ustawienie jest reprezentowane przez

```c++
{{0, 0}, {1, 1}, {2, 2}}
```

Przy implementacji większych plansz (większych niż 3x3, np 1000x1000),
rozwiązania lepiej zakodować z wykorzystaniem [maski bitowej](https://en.wikipedia.org/wiki/Mask_(computing)) w celu oszczędzania pamięci.
W obecnym rozwiązaniu, każde rozwiązanie wymaga `2*wymiar planszy` liczb typu `int`. Z wykorzystaniem maski bitowej wymaganych liczb będzie dużo mniej.
Jednak na prezentowany w tym zadaniu przykład takie rozwiązanie jest bardzo czytelne dla dewelopera kodu.

## Iteracja po polach

Na uwagę zasługują dwa zdefiniowane iteratory dla klasy `GameMap`

```c++
Field *begin();
Field *end();
```

Zadaniem klasy `GameMap` jest przechowywania informacji o polach planszy.
W tym celu wykorzystano `std::array`

```c++
Fields fields;
```

gdzie `Fields` to dwu wymiarowa tablica

```c++
using Fields = std::array<std::array<Field, 3>, 3>;
```

Na zajęciach poznaliśmy sposób iterowania po takiej strukturze (dwuwymiarowej tablicy) z wykorzystaniem pętli `range-for`

```c++
for(auto &row : fields)
{
    for(auto &field : row)
        std::cout << field << " ";
    std::cout << std::endl;
}
```

Za pomocą iteratorów `begin()` oraz `end()` zdefiniowanych w klasie `GameMap`, iterowanie po polach planszy jest łatwiejsze.
Przyjrzyjmy się najpierw definicji tych iteratorów

```c++
Field *GameMap::begin()
{
    return fields.front().begin();
}

Field *GameMap::end()
{
    return fields.back().end();
}
```

Odpowiednio `front/back` zwraca referencje na pierwszy ostatni element (w tym wypadku na pierwszy/ostatni rząd tablicy dwuwymiarowej), `begin/end` zwraca iterator wskazujący odpowiedno na początek/koniec.

Z tak zdefiniowanymi iteratorami w klasie `GameMap` iteracja po wszystkich polach wygląda w następujący sposób

```c++
GameMap map;
for (auto &field : map)
    std::cout << field << " ";
```

Wykorzystaliśmy tutaj tylko jedną pętlę `for`!
Takie rozwiązanie jest szczególnie wygodne jeśli rozważylibyśmy rozszerzenia do gry np. do planszy trójwymiarowych!
Pozostałe algorytmy które będą korzystać z takich pętli nie będą musiały być zmieniane dla zmiany wymiarowości planszy!

## Minimax

Omawiany program oferuje grę z przeciwnikiem z prostym AI.
Zaimplementowano w tym celu algorytm [**Minimax**](https://en.wikipedia.org/wiki/Minimax).
Bardzo interesujący tutorial jak napisać taki algorytm można znaleźć [tutaj](https://www.youtube.com/watch?v=trKjYdBASyQ).
Co prawda w źródle prezentowana jest implementacja w języku `javascript`, ale to nie powinno być utrudnieniem dla czytelnika.

Drobny komentarz odnośnie zaimplementowanego algorytmu `Minimax`.
Przyjrzyjmy się funkcji `double Minimax::Minimizing(int depth)`

```c++
    double Minimax::Minimizing(int depth)
    {
        double bestScore = Constants::infty;
        Field lastPlayer = players.GetLastOther();
        for (auto &player : players.GetOthers())
        {
            for (auto &field : map)
            {
                if (field == Field::_)
                {
                    field = player;
                    double score;
                    if (player == lastPlayer)
                        score = Layer(depth + 1, true);
                    else
                        score = Layer(depth + 1, false);

                    field = Field::_;
                    bestScore = std::min(score, bestScore);
                }
            }
        }
        return bestScore;
    }
```

Minimalizacja (czyli uruchomienie funkcji `Minimizing`) odbywa się w turze przeciwników.
Przedstawiona funkcja jest przygotowana do rozszerzenia gry do większej liczby graczy, dlatego w tej funkcji iterujemy po dostępnych pozostałych graczach.
W przypadku gdy odbywa się ruch ostatniego gracza 

```c++
if (player == lastPlayer) 
    score = Layer(depth + 1, true);
```

następuje ruch gracza dla które został uruchomiony algorytm `Minimax`, czyli będzie uruchomiona funkcja maksymalizująca wynik.

## Co można zrobić więcej

Każdy program można ulepszać w "nieskończoność".
W ramach treningu możesz spróbować rozbudować omawiany program o kilka dodatkowych elementów:

- wyekstrahować z klasy `GameMap` interfejs;
- ulepszyć przechowywanie rozwiązań, dodać możliwośc generowania rozwiązań w locie;
- dodać interfejs `Game`, za pomocą którego będzie można definiować różne "logiki" gry;
- różne ulepszenia (wczytywanie imion graczy, profile graczy, z wykorzystaniem JSON? w tym celu polecam [nlohmann-json](https://github.com/nlohmann/json).

Na koniec chciałem tutaj zostawić interesujący film dotyczący dobrych i złych nawyków w `C++`.

[![Forbidden C++](https://yt-embed.herokuapp.com/embed?v=j0_u26Vpb4w)](https://www.youtube.com/watch?v=j0_u26Vpb4w "Forbidden C++")

**Dziękuję za udział w kursie!**
