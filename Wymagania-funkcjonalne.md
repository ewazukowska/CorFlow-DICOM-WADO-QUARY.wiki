-System przyjmuje plik JSON definiujący filtry, na których podstawie wysyłane jest zapytanie do bazy danych;

-System przekształca otrzymane filtry do formatu URL, zgodnie ze standarden WADO-RS, przy użyciu standardu JSON:API;

-Standard JSON:API rozkłada otrzymany URL na składowe, na podstawie których wyszukiwany jest obraz w bazie;

-Dane charakteryzujące obraz są zwracane do frontendu;

-Obraz wraz z danymi i metadanymi są wyświetlane w aplikacji;