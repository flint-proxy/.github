<div align="center">

<a href="https://github.com/flint-proxy"><img src="https://raw.githubusercontent.com/flint-proxy/.github/main/brand/banner-profile.jpg" alt="Flint: открытые прокси-клиенты и ядра, на которых они работают" width="100%"></a>

[English](README.md) · **Русский**

<p>
  <a href="https://github.com/flint-proxy/flint/releases/latest"><img src="https://img.shields.io/github/v/release/flint-proxy/flint?style=flat-square&color=FF6B00&logo=github&label=desktop" alt="Последний релиз для компьютера"></a>
  <a href="https://github.com/flint-proxy/flint-android/releases/latest"><img src="https://img.shields.io/github/v/release/flint-proxy/flint-android?style=flat-square&color=FF6B00&logo=android&logoColor=white&label=android" alt="Последний релиз для Android"></a>
  <img src="https://img.shields.io/badge/реклама-нет-162B3D?style=flat-square" alt="Без рекламы">
  <img src="https://img.shields.io/badge/телеметрия-по_согласию-162B3D?style=flat-square" alt="Телеметрия только по согласию">
  <img src="https://img.shields.io/badge/приложения-GPL--3.0-2B6CB0?style=flat-square" alt="Приложения под GPL-3.0">
</p>

</div>

Flint подключает к прокси-серверу: вашему собственному или вашего провайдера. Мы ничего не продаём и серверов не даём.

## Скачать

| Устройство | Что ставить |
| :--- | :--- |
| **macOS, Windows, Linux** | [Flint](https://github.com/flint-proxy/flint/releases/latest), родное окно в каждой системе |
| **Android 10+** | [Flint для Android](https://github.com/flint-proxy/flint-android/releases/latest) |
| **Роутер Keenetic** | [XKeen, сборка Flint](https://github.com/flint-proxy/XKeen/tree/flint#readme) |
| **Роутер на OpenWrt** | [Nikki, сборка Flint](https://github.com/flint-proxy/OpenWrt-nikki/tree/flint#readme) |

## Два ядра, один конфиг

Всё это работает на любом из двух ядер, и оба читают один и тот же `config.yaml`.

- **[mihomo](https://github.com/flint-proxy/mihomo/blob/compat/README.ru.md)** на Go стоит по умолчанию. Это релизы апстрима с отпечатками свежих браузеров и исправлениями для новых серверов Xray-core.
- **[Concord](https://github.com/flint-proxy/concord)** на Rust занимает меньше памяти: 21 МБ против 44 МБ на нашем стенде OpenWrt.

Схема и список репозиториев — в [английской версии](README.md#how-the-repositories-fit-together).

## Нашли ошибку?

Напишите в issues [flint](https://github.com/flint-proxy/flint/issues) или [flint-android](https://github.com/flint-proxy/flint-android/issues), можно по-русски. Об уязвимости сообщайте через **Security › Report a vulnerability** нужного репозитория.
