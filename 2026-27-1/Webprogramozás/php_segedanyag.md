mb_strlen() - ékezetes karakterekre is jó

# PHP Segédanyag
## PHP fájl futtatása
Terminálban a gyökérkönyvtárból: 
    ```php -S localhost:3000 ```
Böngészőben:
    ```localhost:3000/mappa/fájl.php```

## Egyetemi gépen!!!
Módosítsd a C:/tools/php85/php.ini fájlt: vedd ki a ;-t a fileinfo és a pdo_sqlite kiegészítők sorának elejéről, hogy ezek a szükséges kiegészítők is engedélyezve legyenek!

## Operátorok
- Szövegösszefűzés: ```alma . fa //almafa```
- ```$a <=> $b:``` összehasonlítás (-1, 0, 1)
- ```$a ?? $b ?? $c:``` az első nem NULL
- ``` $a ?: $b:``` megegyezik $a ? $a : $b
- @ operátor: hibaüzenet kiírásának elnyomása

## Szigorú típusosság
```declare(strict_types=1);```

## Szuperglobális változók
- $_GET ```$_GET["valami"]```
    - QUERY_STRING-ben érkező név=érték pároknak
megfelelő tömb, a név a kulcs
- $_POST ```$_POST["valami"]```
    - a standard inputon érkező név=érték pároknak
megfelelő tömb, ahol a név a kulcs
- $_SERVER
    -  az összes környezeti változót tartalmazza
- $_FILES
    - a feltöltött fájlok helye
- $_COOKIES
    - kliensről érkező sütik

## Tömbök
### Asszociatív tömb
```
$asszTomb = array(
    'alma' => 'piros',
    'korte' => 'sarga',
    'szilva' => 'kek',
);

// vagy
$asszTomb = [
    'alma' => 'piros',   
    'korte' => 'sarga',
    'szilva'  => 'kek',
];

$asszTomb['alma']; //piros
```

### Tömbök bejárása
- foreach
- reset(), next(), prev(), current(), key(), each()

- Összegzés
```
function osszegzes($tomb) {
    $s = 0;
    foreach ($tomb as $szam) {
    $s = $s + $szam;
    }
    return $s;
}
$x = [1, 3, -2, 8];
$result = osszegzes($x)
```
### Tömbműveletek
- másolás: ```array_map(callable $fn, array $x)```
- kiválogatás: ```array_filter(array $x, callable $fn)```
```
$numbers = [1, 2, 3, 4, 5];
$evens = array_filter($numbers, function ($e) {
    return $e % 2 === 0;
});
```
- reduce: ```array_reduce(array $x, callable $fn, $initial)```
- sum: ```array_sum(array $x)```
- iteráció: ```array_walk(array $x, callable $fn) ```
- eldöntés:  ```in_array($mit, $tömb) ```
- lineáris keresés (kulcs): ```array_search($mit, $tömb) ```
- rendezés: ```sort($tömb) ```
- keverés: ```shuffle($tömb) ```
- tömb kulcsai tömbként: ```array_keys($tömb) ```
- tömb értékei tömbként: ```array_values($tömb)```
- kulcs szerepel e a tömb kulcsai között: ```array_key_exists($kulcs, $tömb)  ```

## Alternatív szintaxis

```
<!-- Kiírás -->
<?= $valtozo ?>

<!-- Elágazás -->
<?php if (felt) : ?>
    HTML sablon kód
<?php else : ?>
    HTML sablon kód
<?php endif ?>

<!-- Ciklus -->
<?php foreach($arr as $e) : ?>
    HTML sablon kód
<?php endforeach ?>
```

```
<ul>
    <?php foreach($errors as $error) : ?>
    <li><?= $error ?></li>
    <?php endforeach ?>
</ul>
```

## Validáció
### Validáció példa
```
function validate(array $post, array &$data, array &$errors): bool
{
    $data['name'] = trim($post['name'] ?? '');
    $data['email1'] = trim($post['email1'] ?? '');
    $data['email2'] = trim($post['email2'] ?? '');
    $errors = [];

    if ($data['name'] === '') {
        $errors['name'] = 'A név nem lehet üres!';
    }
    if ($data['email1'] === '') {
        $errors['email1'] = 'Az első e-mail-cím kötelező!';
    } elseif (filter_var($data['email1'], FILTER_VALIDATE_EMAIL) === false) {
        $errors['email1'] = 'Az első e-mail-cím hibás!';
    }
    if ($data['email2'] !== '' && filter_var($data['email2'], FILTER_VALIDATE_EMAIL) === false) {
        $errors['email2'] = 'A második e-mail-cím hibás!';
    }
    return $errors === [];
}

$data = ['name' => '', 'email1' => '', 'email2' => ''];
$errors = [];
```

**filter_var(input, kulcsszó)**
- ```filter_var($input['sugar'], FILTER_VALIDATE_FLOAT)```

Email
- ``` $email = filter_var($_POST['email'], FILTER_SANITIZE_EMAIL)```
- ```filter_var($email, FILTER_VALIDATE_EMAIL)```

Regex
```
filter_var($string, FILTER_VALIDATE_REGEXP, [
    "options"=>[
    "regexp"=>"/^M(.*)/",
    ],
]) 
```

### PHP filterek
- FILTER_DEFAULT (szöveg)
- FILTER_VALIDATE_BOOLEAN
- FILTER_VALIDATE_EMAIL
- FILTER_VALIDATE_FLOAT
- FILTER_VALIDATE_INT
- FILTER_VALIDATE_IP
- FILTER_VALIDATE_MAC
- FILTER_VALIDATE_REGEXP
- FILTER_VALIDATE_URL



## Adatbázis dolgok

### Basic SQL példa
```
CREATE TABLE `albumok` (
  `id`    INTEGER PRIMARY KEY AUTOINCREMENT,
  `egyuttes`  TEXT,
  `cim`   TEXT NOT NULL,
  `ev`    INTEGER NOT NULL
);
INSERT INTO `albumok` (`id`, `egyuttes`, `cim`, `ev`) VALUES (1,'Guns n'' Roses','Appetite for destruction',1986);
INSERT INTO `albumok` (`id`, `egyuttes`, `cim`, `ev`) VALUES (2,'Aerosmith','Get a grip',1993);

CREATE TABLE `zeneszamok` (
  `id`    INTEGER PRIMARY KEY AUTOINCREMENT,
  `szerzo`    TEXT,
  `cim`   TEXT NOT NULL,
  `hossz` INTEGER,
  `album_id`  INTEGER NOT NULL,
  FOREIGN KEY(`album_id`) REFERENCES `albumok`(`id`) ON UPDATE RESTRICT ON DELETE RESTRICT
);
INSERT INTO `zeneszamok` (`id`, `szerzo`, `cim`, `hossz`, `album_id`) VALUES (1, NULL, 'Cryin', 309, 2);
INSERT INTO `zeneszamok` (`id`, `szerzo`, `cim`, `hossz`, `album_id`) VALUES (2, NULL, 'Crazy', 314, 2);
INSERT INTO `zeneszamok` (`id`, `szerzo`, `cim`, `hossz`, `album_id`) VALUES (6, NULL, 'Paradise City', 406, 1);
INSERT INTO `zeneszamok` (`id`, `szerzo`, `cim`, `hossz`, `album_id`) VALUES (7, NULL, 'Sweet Child o'' Mine', 355, 1);
```
### PDO
- ```$pdo = new PDO("sqlite:./zene.sqlite")```
    - kapcsolódás az adatbázishoz
- ```$pdo = null ```
    - kapcsolat bontása
- ```$stmt = $pdo->query("sql") ```
    - lekérdezések (SELECT) futtatása
- ```$db = $pdo->exec("sql") ```
    - nem lekérdezések esetén
- ```$stmt = $pdo->prepare("sql") ```
    - paraméteres SQL utasítások előkészítése
- ```$siker = $stmt->execute(paraméter_tömb) ```
    - az előkészített SQL utasítás futtatása a paraméterek behelyettesítésével
- ```$adattomb = $stmt->fetchAll() ```
    -  lekérdezés eredményének eltárolása tömbben

## Hibakezelés

```$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);```

```
try {
  $kapcsolat = connect("sqlite:./zene.sqlite");

  execute($kapcsolat, 
    "INSERT INTO `zeneszamok` (`cim`) VALUES (:cim)",
    [ "cim" => "Joyride" ]
  );
}
catch (PDOException $e) {
  var_dump($e->errorInfo);
}
```



### Végrehajtás
```
$kapcsolat
  ->prepare(
    "INSERT INTO `albumok` (`egyuttes`, `cim`, `ev`) VALUES (:egyuttes, :cim, :ev)"
  )
  ->execute([
    "egyuttes"  => "Roxette",
    "cim"       => "Joyride",
    "ev"        => 1991
  ]);

$id = $kapcsolat->lastInsertId();
var_dump($id);

// vagy segédfvel

execute($kapcsolat,
  "INSERT INTO albumok (egyuttes, cim, ev) values (:egyuttes, :cim, :ev)",
  [
    "egyuttes"  => "Roxette",
    "cim"       => "Joyride",
    "ev"        => 1991
  ]
);

$id = $kapcsolat->lastInsertId();
```
## Lekérdezések
### Paraméter nélküli lekérdezés
```
$stmt = $kapcsolat->query("SELECT * FROM `albumok`");
$albumok = $stmt->fetchAll();
var_dump($albumok);
```

### Paraméteres lekérdezés
```
$stmt = $kapcsolat->prepare("SELECT * FROM `zeneszamok` WHERE `album_id` = :album_id");
$stmt->execute([
  "album_id" => 1
]);
$zeneszamok = $stmt->fetchAll();
var_dump($zeneszamok);

//vagy segédfvel

$zeneszamok = query($kapcsolat, 
  "SELECT * from zeneszamok where album_id = :album_id", 
  [ "album_id" => 1 ]
);
```

## Adatbázis segédfüggvények
### Connect
```
function connect(string $connection_string, string $username = '', string $password = '') {
  $pdo = new PDO($connection_string, $username, $password);
  $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
  return $pdo;
}
```

### Query
```
function query(PDO $connection, string $sql, $parameters = []) {
  $stmt = $connection->prepare($sql);
  $stmt->execute($parameters);
  return $stmt->fetchAll();
}
```

### Execute
```
function execute(PDO $connection, string $sql, $parameters = []) {
  return $connection
    ->prepare($sql)
    ->execute($parameters);
}
```

<footer>Made with ❤️ by Liza</footer>