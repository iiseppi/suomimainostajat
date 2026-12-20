# FortiGate-listat

Itsestään päivittyvät estolistat FortiGateen (FortiOS 7.6 ja 8.0). FortiGate hakee
listat itse **External Feeds** -toiminnolla. Varhaisissa 7.6-versioissa (esimerkiksi
7.6.0) sen nimi on **Threat Feeds**.

Ohje perustuu Fortinetin dokumentaatioon. Sitä ei ole testattu oikealla
FortiGatella.

## Listat

| Tiedosto | Tyyppi | Sisältö | Rivejä noin |
|---|---|---|---|
| `suomi_mainokset.txt` | Domain Name | Suomalaiset mainos- ja seurantadomainit | 20 |
| `laitteet.txt` | Domain Name | Laitteiden ja käyttöjärjestelmien seuranta (HaGeZi) | 6 900 |
| `mainokset.txt` | Domain Name | Mainos- ja seurantadomainit (StevenBlack, Cameleon) | 27 000 |
| `disconnect.txt` | Domain Name | Mainosverkot alidomaineineen (Disconnect) | 5 400 |
| `host.txt` | Domain Name | Haittaohjelmat, huijaukset ja roskaposti (StevenBlack) | 20 000 |
| `windows_spy.txt` | Domain Name | Windowsin telemetria, lisäpalvelut **ja Windows Update** | 430 |
| `windows_spy_ip.txt` | IP Address | Windowsin telemetrian IP-osoitteet | 10 |

Osoitteet ovat muotoa
`https://raw.githubusercontent.com/iiseppi/suomimainostajat/master/fortigate/lists/mainokset.txt`.

### Ero UniFi-listoihin

FortiGaten DNS-suodatin tulkitsee rivit tarkasti
([Fortinetin testi, FortiOS 7.6.7](https://community.fortinet.com/fortigate-3/technical-tip-how-the-domain-name-external-feed-entries-behave-when-used-in-dns-filtering-228766)):

| Rivi | Estää | Ei estä |
|---|---|---|
| `example.com` | `example.com` | `www.example.com` |
| `*.example.com` | `www.example.com` | `example.com` |

* `laitteet.txt` ja `disconnect.txt` tulevat lähteistä, jotka tarkoittavat koko
  domainia. Niissä on jokaisesta nimestä molemmat rivit.
* Näissä kahdessa on kaikki lähteen nimet, myös ne, jotka ovat toisella listalla tai
  eivät itse vastaa. Toinen lista estäisi vain tarkan nimen, ja vastaamattomankin
  nimen alidomainit voivat toimia.
* Muut listat ovat samat kuin kansiossa `unifi/lists/`. Niissä on tarkkoja nimiä.

## Käyttöönotto

### 1. Lisää listat

Liitä CLI:hin. Jokainen domain-lista tarvitsee oman `category`-numeron väliltä
192–221. Vaihda numerot, jos ne ovat jo käytössä.

```text
config system external-resource
    edit "suomi_mainokset"
        set type domain
        set category 192
        set resource "https://raw.githubusercontent.com/iiseppi/suomimainostajat/master/fortigate/lists/suomi_mainokset.txt"
        set server-identity-check full
        set refresh-rate 1440
    next
    edit "laitteet"
        set type domain
        set category 193
        set resource "https://raw.githubusercontent.com/iiseppi/suomimainostajat/master/fortigate/lists/laitteet.txt"
        set server-identity-check full
        set refresh-rate 1440
    next
    edit "mainokset"
        set type domain
        set category 194
        set resource "https://raw.githubusercontent.com/iiseppi/suomimainostajat/master/fortigate/lists/mainokset.txt"
        set server-identity-check full
        set refresh-rate 1440
    next
    edit "disconnect"
        set type domain
        set category 195
        set resource "https://raw.githubusercontent.com/iiseppi/suomimainostajat/master/fortigate/lists/disconnect.txt"
        set server-identity-check full
        set refresh-rate 1440
    next
    edit "host"
        set type domain
        set category 196
        set resource "https://raw.githubusercontent.com/iiseppi/suomimainostajat/master/fortigate/lists/host.txt"
        set server-identity-check full
        set refresh-rate 1440
    next
end
```

`refresh-rate 1440` hakee listan kerran vuorokaudessa (oletus on 5 minuuttia).
`server-identity-check full` tarkistaa palvelimen varmenteen.

Saman voi tehdä käyttöliittymässä: **Security Fabric → External Connectors →
Create New → Domain Name**.

### 2. Tee DNS-suodatin

```text
config dnsfilter profile
    edit "mainosesto"
        set block-action block
        config ftgd-dns
            set options error-allow
            config filters
                edit 1
                    set category 192
                    set action block
                next
                edit 2
                    set category 193
                    set action block
                next
                edit 3
                    set category 194
                    set action block
                next
                edit 4
                    set category 195
                    set action block
                next
                edit 5
                    set category 196
                    set action block
                next
            end
        end
    next
end
```

* `block-action block` vastaa heti, että nimeä ei ole (NXDOMAIN), joten sivu ei jää
  odottamaan mainosta. Oletus `redirect` ohjaa Fortinetin estosivulle, ja
  HTTPS-sivuilla se aiheuttaa varmennevaroituksen.
* `error-allow` päästää nimikyselyt läpi, jos FortiGuard ei vastaa.

Käyttöliittymässä listat ovat kohdassa **Security Profiles → DNS Filter →
FortiGuard Category Based Filter → Remote Categories**. `block-action` on vain
CLI:ssä.

### 3. Ota suodatin käyttöön

Liitä profiili siihen, mistä nimikyselyt kulkevat:

* **Laitteet kysyvät nimet ulkoiselta nimipalvelimelta:** Policy & Objects →
  Firewall Policy, internetiin menevä sääntö, **DNS Filter** → `mainosesto`.
* **Verkossa on oma nimipalvelin:** sama asetus sääntöön, jonka kautta tämä
  palvelin pääsee internetiin.
* **FortiGate on nimipalvelin:** Network → DNS Servers → DNS Service on Interface,
  **DNS Filter** → `mainosesto`. Se toimii tiloissa Recursive ja Forward to System
  DNS.

### 4. Tarkista

```text
diagnose sys external-resource stats
```

`valid lines` kertoo hyväksytyt ja `error lines` hylätyt rivit. Kokeile sitten
verkon laitteelta: nimen `ad.doubleclick.net` ei pitäisi löytyä.

```text
nslookup ad.doubleclick.net
```

Estetyt kyselyt näkyvät kohdassa Log & Report → Security Events → DNS Query.

## Valinnaiset Windows-listat

* **`windows_spy.txt`** estää myös Windows Updaten. Jos haluat sen silti, lisää se
  kuten muut listat omalla numerollaan (esimerkiksi 197) ja lisää sama numero
  DNS-suodattimeen.
* **`windows_spy_ip.txt`** on IP-lista: External Connectors → Create New → **IP
  Address**. Tee sitten palomuurisääntö, jonka Destination on tämä lista ja Action
  **DENY**, ja siirrä se internetiin päästävän säännön yläpuolelle.

## Sivuston salliminen (whitelist)

Avaa DNS-suodatin ja valitse **Static Domain Filter → Domain Filter → Create New**.
Se käsitellään ennen listoja. Esimerkissä sallitaan kernel.org:

| Domain | Type | Action |
|---|---|---|
| `kernel.org` | Simple | Allow |
| `*.kernel.org` | Wildcard | Allow |

## Huomioitavaa

* **Lisenssi:** Domain Name -listat otetaan käyttöön FortiGuard-kategoriasuodattimen
  alta, ja Fortinetin mukaan se vaatii FortiGuard Web Filter -lisenssin. Yhteisön
  mukaan ulkoiset listat toimivat myös ilman, mutta virallista vahvistusta ei ole
  löytynyt.
* **`disconnect.txt` estää kokonaisia domaineja**, myös joitain tavallisia
  sivustoja, kuten phonearena.com ja clickhouse.com. Salli tarvitsemasi tai jätä
  lista pois.
* **Kumppanuuslinkit:** mainosten ja kumppanuusohjelmien linkit eivät aukea, koska
  ne kulkevat mainosverkkojen kautta.
* **Salattu DNS:** FortiGate näkee DoH- ja DoT-kyselyt vain, jos liikenne puretaan
  (Full SSL Inspection). Muuten selaimen oma salattu DNS kiertää eston.
* **FortiGuard:** kategoriasuodatin kysyy domainien luokituksia Fortinetin
  palvelimilta.
* **Rajat:** pienimmissä malleissa 1 000 000 domainia ja 32 Mt tiedostoa kohti. Nämä
  listat ovat yhteensä noin 60 000 riviä.
* **Katkokset:** jos GitHub ei vastaa, FortiGate käyttää edellistä listaa, myös
  uudelleenkäynnistyksen jälkeen.

## Päivittyminen ja lisenssit

Listat syntyvät samassa yöllisessä ajossa kuin UniFi-listat:
`unifi/build_lists.py --out unifi/lists --fortigate-out fortigate/lists`. Jos jokin
lista kutistuisi yli 25 %, mitään ei tallenneta.

Lisenssit ovat kansiossa [`LICENSES/`](../LICENSES/README.md).

## Lähteet

Fortinetin dokumentaatio (FortiOS 8.0, samat sivut ovat myös versiolle 7.6):
[External feeds](https://docs.fortinet.com/document/fortigate/8.0.0/administration-guide/9463),
[listan lisääminen](https://docs.fortinet.com/document/fortigate/8.0.0/administration-guide/379433),
[Domain name external feed](https://docs.fortinet.com/document/fortigate/8.0.0/administration-guide/195303),
[IP address external feed](https://docs.fortinet.com/document/fortigate/8.0.0/administration-guide/891236),
[DNS-suodatin](https://docs.fortinet.com/document/fortigate/8.0.0/administration-guide/572589),
[Local domain filter](https://docs.fortinet.com/document/fortigate/8.0.0/administration-guide/529838),
[DoT ja DoH](https://docs.fortinet.com/document/fortigate/8.0.0/administration-guide/620551).
