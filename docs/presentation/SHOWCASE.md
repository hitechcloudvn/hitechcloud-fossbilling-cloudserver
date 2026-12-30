<p align="center"><img src="images/banner-en.png" alt="HiTechCloud Cloud Server for FOSSBilling"></p>

# HiTechCloud Cloud Server for FOSSBilling: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

A FOSSBilling product type that delivers HiTechCloud Cloud Server on activation.

Download: [PowerPoint](hitechcloud-fossbilling-cloudserver-en.pptx) · [PDF](hitechcloud-fossbilling-cloudserver-en.pdf)

## Sell cloud servers from the panel you already run

| Before | With this project |
| --- | --- |
| A paid cloud server waits until staff order it in another portal | Activation places the order and pays it from your credit |
| A failed payment can turn into a second order | A retry pays the open invoice again, it never orders twice |
| Customers open a ticket to restart a virtual machine | Start, stop and reboot buttons in the FOSSBilling client area |

## What the FOSSBilling module does

<img src="images/features-en.png" alt="Order on activation; VM power; Renewal; Product import; Real suspension; Cancel and delete">

## From paid invoice to a running server

<img src="images/flow-en.png" alt="Order activated → Order sent → Credit payment → Server delivered">

## Inside the FOSSBilling module

| Part | What it does |
| --- | --- |
| Service.php | Product type class, built on BaseService of the core |
| Api/Admin.php | Test connection, product import, service info, actions, change package |
| Api/Client.php | Service info and actions; a client reaches only their own orders |
| templates/ | Twig pages for settings, product configuration, admin and client areas |
| manifest.json | Extension name, version and requirements |

## Install on FOSSBilling

1. Extract the release zip into modules/
2. Activate HiTechCloud Cloud Server in Extensions
3. Set OTE sandbox, token and markup, then Test connection
4. Import products, review them and enable what you sell

```bash
cd /path/to/fossbilling
unzip hitechcloud-fossbilling-cloudserver-vX.Y.Z.zip \
  -d modules/

# Admin > Extensions > activate
#   HiTechCloud Cloud Server
# module settings: OTE sandbox, token, markup
# Test connection, then Import products
```

## Check these before you sell

- **Tested on FOSSBilling 0.8.9 with OTE.** Import, activation, renewal, package change, cancel and delete ran. VM power is covered by mock tests only
- **Requirements.** FOSSBilling 0.8.x, PHP 8.3+, a HiTechCloud account with a personal token and enough credit
- **Package change through the API.** FOSSBilling has no upgrade hook: call the admin API method change_package of this module
- **VM calls not simulated on OTE.** Suspend was answered with 501 ote_not_simulated and reported as an error; it is not verified on production

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hitechcloud-fossbilling-cloudserver-en.pdf)
