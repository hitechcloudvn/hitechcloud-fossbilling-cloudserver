<p align="center"><img src="docs/presentation/images/banner-en.png" alt="HiTechCloud Cloud Server for FOSSBilling: A FOSSBilling product type that delivers HiTechCloud Cloud Server on activation"></p>

# HiTechCloud Cloud Server for FOSSBilling

**English** · [Tiếng Việt](README.vi.md)

FOSSBilling module `Servicehitechcloudcloudserver` that adds a product type for HiTechCloud Cloud Server 2026, AMD EPYC, Cloud VDS, OpenClaw, Hermes Agent, VMware, Private Cloud and pay-as-you-go VPS. Your customers order and pay in FOSSBilling; the module orders the service on your [my.hitechcloud.vn](https://my.hitechcloud.vn) account through the public User API and pays it from your credit. The shared code of [hitechcloud-fossbilling-core](https://github.com/hitechcloudvn/hitechcloud-fossbilling-core) ships inside the release zip.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hitechcloud-fossbilling-cloudserver-en.pptx), [PDF](docs/presentation/hitechcloud-fossbilling-cloudserver-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the FOSSBilling module does: Order on activation; VM power; Renewal; Product import; Real suspension; Cancel and delete"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Order activated → Order sent → Credit payment → Server delivered"></p>

## Requirements

FOSSBilling 0.8.x, PHP 8.3+, a my.hitechcloud.vn account with a personal access token (`hbuat_…`) and enough account credit.

## Install

1. Download `hitechcloud-fossbilling-cloudserver-vX.Y.Z.zip` from [Releases](https://github.com/hitechcloudvn/hitechcloud-fossbilling-cloudserver/releases) and extract it into FOSSBilling's `modules/` directory (you get `modules/Servicehitechcloudcloudserver/`, dependencies included).
2. Admin → Extensions → activate **HiTechCloud Cloud Server**.
3. Open its settings: environment (start with **OTE sandbox**), token, *pay upstream invoices from account credit*, markup.
4. Click **Test connection**, then **Import products** (they are created disabled so you can review names and prices).
5. For each product, tab *Configuration*: HiTechCloud product id (filled by the import), suspension mode, cancellation mode, optional config options JSON (for example the OS image: `{"3656": {"21223": 1}}`, ids from `GET /order/{product_id}`).

## Function mapping

| FOSSBilling | HiTechCloud User API |
|---|---|
| Order activation (`create` + `activate`) | `POST /order/{product_id}` with cycle, hostname/domain and config options, then `POST /invoice/{id}/credit`. The upstream service id is stored; a retry only pays the open invoice again, it never orders twice. |
| Renewal (`renew`) | `POST /service/{id}/renew` + credit payment; unpaid → renewal fails with the reason |
| Suspend / unsuspend | Suspends / unsuspends every VM of the service (`POST /service/{id}/vms/{vm}/suspend\|unsuspend`). |
| Cancel | `POST /service/{id}/cancel` at end of period (default) or immediately (product setting) |
| Uncancel | Not in the User API → fails with an explanation |
| Delete order | Terminates upstream (`immediate=true`) unless already cancelled, then removes the local record |
| Change package | Admin API `admin/servicehitechcloudcloudserver/change_package` → `POST /service/{id}/upgrade` (FOSSBilling has no upgrade hook) |
| Client area | Service details, VM list with start / stop / reboot |
| Test connection | `GET /details` |
| Product import | `admin/servicehitechcloudcloudserver/import`: products of the group with marked-up prices (1M/3M/6M/1Y/2Y/3Y) |

## Limitations

- Suspension, uncancel and package changes depend on what the User API offers; unsupported actions **fail with a clear message** instead of pretending to succeed.
- The upstream service is billed to your HiTechCloud account from the moment it is created, independently of your customer's payment.
- On OTE, writes are simulated and some endpoints (VM power, upgrade options) answer `501 ote_not_simulated`.

## Tested

Installed on FOSSBilling 0.8.9 (PHP 8.5) against OTE (27/12/2026, sandbox account): product import with markup, order activation (order + credit payment), renewal, package change, cancellation request, delete. VM suspension and the VM list answered `501 ote_not_simulated` on OTE and the module reported that error (not a success); VM power actions are therefore only covered by mock tests.

CI runs the shared lifecycle test-suite of the core against this module with a mock HTTP handler (no network).

## License

MIT

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md) · [Changelog](CHANGELOG.md)
