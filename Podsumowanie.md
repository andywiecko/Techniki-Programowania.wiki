# Podsumowanie

- [Podsumowanie](#podsumowanie)
  - [Start i pętla gry](#start-i-p%c4%99tla-gry)
  - [Sprawdzanie wygranej](#sprawdzanie-wygranej)
  - [Iteracja po polach](#iteracja-po-polach)
  - [Minimax](#minimax)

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

TODO

## Iteracja po polach

TODO

## Minimax

TODO
