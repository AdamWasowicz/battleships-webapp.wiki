# Battleships-WebApp

Projekt umożliwia symulacje gry w statki. [Battleships (game)](https://en.wikipedia.org/wiki/Battleship_(game))

## Jak uruchomić?
### Bez Dockera:
w folderze FrontEnd
```
npm install
npm run start
```
BackEnd:
* używając Visual Studio skompiluj projekt z opcją IIS Express albo opublikuj BackEnd na IIS lub w innym miejscu, 
ważne jest to aby FrontEnd miał dostęp do BackEnd'u.
* jeżeli BackEnd jest na innym porcie niż 55545 (domyślny) to należy zmienić wartość w pliku webpack.config.js lub webpack.config.prod.js w FrontEnd
```
[webpack.config.js, webpack.config.prod.js]
new EnvironmentPlugin({
      
      REACT_APP_API_URL: process.env.REACT_APP_API_URL != null
      ? process.env.REACT_APP_API_URL 
      : 'http://localhost:55545',
})
```
### Zmiana adresu API w FrontEnd-Angular:
```
#Dla wersji bez dockera
[environment.ts]
export const environment = {
  production: false,
  API_URL: 'http://localhost:55545'
};

#Dla wersji z dockerem
[environment.prod.ts]
export const environment = {
  production: true,
  API_URL: 'http://localhost:8000'
};
```

### Docker
W głównym folderze
```
#Wersja react
docker-compose 'docker-compose-react.yaml' up

#Wersja angular
docker-compose 'docker-compose-angular.yml' up

#Wersja react + angular
docker-compose 'docker-compose-both-yml' up
```

## Jak użyć:
### Home page:
Główna strona zawiera formularz w którym należy wpisać:
* nazwę dla gracza nr. 1
* nazwę dla gracza nr. 2
* maksymalną liczbę tur
Po chwili z BackEnd'u zostanie odebrany zapis symulacji która zostanie przedstawiona w postaci prostej animacji.

### Simulation Page:
Na dole znajdują się następujące elementy:
* licznik tur
* guzik powrotu do strony głównej
* obsługa opóźnienia animacji (im mniejsza wartość tym szybsza animacja)
* przycisk pauzy/wznowienia animacji

## Logika symulacji:
### BackEnd:
* większość logiki jest identyczna do implementacji konsolowej [Battleships](https://github.com/AdamWasowicz/Battleships)
* jedyną różnicą jest to że w implementacji konsolowej komunikaty są wyświetlane na konsoli
* w tej implementacji BackEnd zwraca obiekt zawierający przebieg symulacji oraz dane potrzebne do pokazania jej przebiegu

### FrontEnd:
* co turę do tablicy przechowującej ruchy wykonane do obecnej tury jest dodawana nowa współrzędna
* z tej tablicy jest robiona mapa która jest wykorzystywana podczas tworzenia każdego bloku w animacji
* identycznie jest w przypadku statków, z wyjątkiem dodawania co turę nowych elementów. zawartość statków się nie zmienia
