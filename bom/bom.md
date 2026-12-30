# Bill of Materials (BOM)

**For v1.3, we recommend [ordering from JLCPCB with assembly](../README.md#order-v13-from-jlcpcb).** JLCPCB fits the surface-mount parts; you only need to buy and solder the GPIO header and two DB9 connectors.

If you'd rather assemble a bare board yourself, the table below lists the parts you'll need.

> [!NOTE]
> This v1.3 BOM was generated in December 2026 using Hydrogen by [Adom](https://adom.inc/). Supplier listings and stock can change. Before ordering, verify part numbers, quantities, footprints, and availability. Check any substitutions against the [v1.3 schematic](../schematics/Schematic_BMC-joy-PCB_v1.3.png) and PCB.

| Index | Reference | Manufacturer Part Number | Manufacturer Name | Description | Quantity | Digi-Key Part Number | Datasheet |
|-------|-----------|--------------------------|-------------------|-------------|----------|----------------------|-----------|
| 1 | GPIO | SFH11-PBPC-D20-RA-BK | Sullins Connector Solutions | CONN HDR 40POS 0.1 GOLD PCB R/A | 1 | [S9208-ND](https://www.digikey.no/en/products/detail/sullins-connector-solutions/SFH11-PBPC-D20-RA-BK/1990101) | [DataSheet](https://s3.amazonaws.com/catalogspreads-pdf/PAGE123%20.100%20SFH11%20SERIES%20FEMALE%20HDR%20ST%20RA.pdf) |
| 2 | J1, J2 | 2301843-1 | TE Connectivity AMP Connectors | CONN D-SUB PLUG 9POS R/A SOLDER | 2 | [A132510-ND](https://www.digikey.no/en/products/detail/te-connectivity-amp-connectors/2301843-1/7776536) | [DataSheet](https://www.te.com/usa-en/product-2301843-1.datasheet.pdf) |
| 3 | REG | HT7550-1 | UMW | IC REG LINEAR 5V 100MA SOT89-3 | 1 | [4518-HT7550-1CT-ND](https://www.digikey.no/en/products/detail/umw/HT7550-1/17635253) | [DataSheet](https://www.umw-ic.com/static/pdf/50f0291342dc480ca9b1da386971e0aa.pdf) |
| 4 | ESD1–ESD4 | SRV05-4.TCT | Semtech Corporation | TVS DIODE 5VWM 17.5VC SOT23-6 | 4 | [SRV05-4CT-ND](https://www.digikey.no/en/products/detail/semtech-corporation/SRV05-4-TCT/1000944) | See product page |
| 5 | C1, C2 | GRM188R61E106MA73D | Murata Electronics | CAP CER 10UF 25V X5R 0603 | 2 | [490-7202-1-ND](https://www.digikey.no/en/products/detail/murata-electronics/GRM188R61E106MA73D/3900497) | [DataSheet](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/8942/Chip_Multilayer_CAT2021_MLCC.pdf) |
| 6 | R1–R10 | ERJ-3EKF1001V | Panasonic Industry | RES SMD 1K OHM 1% 1/10W 0603 | 10 | [P1.00KHCT-ND](https://www.digikey.no/en/products/detail/panasonic-industry/ERJ-3EKF1001V/196032) | [DataSheet](https://industrial.panasonic.com/cdbs/www-data/pdf/RDA0000/AOA0000C304.pdf) |

The DEBUG header (1x3, 2.54 mm pitch) is optional and not listed.

## Digi-Key BOM file

[digikey-bom-v1.3.csv](digikey-bom-v1.3.csv) lists the parts for one board. Upload it to Digi-Key's BOM Manager, or use "Upload a List" from the cart, then multiply the quantities by the number of boards you are building.

## Substitutes

- **REG:** the MCP1702T-5002E/MB used on v1.0 has the same pinout and fits the same footprint.
- **ESD1–ESD4:** the ESDA5V3SC5 used on v1.0 (SOT-23-5) also fits. Its five pins land on pads 1, 2, 3, 4 and 6, leaving the middle pad 5 empty.
