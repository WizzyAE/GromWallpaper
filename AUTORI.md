# Grom Wallpaper
## Izvori pozadina

Grom Wallpaper sadrži kazalo naslova i poveznica. Slike, videozapisi i sličice dohvaćaju se od vanjskih izvora tijekom pregledavanja i preuzimanja. Nisu dio izdanja na GitHubu. Dostupnost naslova ovisi o izvoru. Poštuj uvjete izvora i prava autora pri osobnoj upotrebi. Za prijavu neispravne poveznice ili zahtjev za uklanjanje navedi izvor i naslov u [prijavi na GitHubu](https://github.com/WizzyAE/GromWallpaper/issues).

Program lokalno sprema biblioteku, pretragu obrađuje na uređaju i ne šalje tvoje pozadine ni postavke na GitHub. Vanjski izvori pri dohvaćanju sadržaja i GitHub pri provjeri i preuzimanju nadogradnji primaju standardne mrežne podatke zahtjeva. Automatsku provjeru možeš isključiti u Postavkama.

- [MotionBGS](https://motionbgs.com/page/about) · 10.212 adresa za PC iz javne karte stranice. [Autorska prava](https://motionbgs.com/page/dmca).
- [LiveWallpapers4Free](https://livewallpapers4free.com/category/4k/) · 2.842 dodatna naslova iz kategorije 4K nakon usporedbe adresa i pojednostavljenih naslova. Naslovi i oznake kategorije ne jamče stvarni format svake datoteke.
- [National Gallery of Art, Washington](https://www.nga.gov/artworks/free-images-and-open-access) · 20.377 djela s primarnim slikama u otvorenom pristupu, odabranih prema dimenzijama u [NGA Open Data](https://github.com/NationalGalleryOfArt/opendata). Metapodaci su objavljeni pod CC0. Slike se dohvaćaju iz NGA IIIF servisa. Muzej nije povezan s aplikacijom.
- Aplikacija može uvesti prepoznate lokalne pozadine iz postojeće instalacije Gromifyja. Za njih vrijede uvjeti pripadajućih autora i izvora.

## Komponente

Od verzije 1.1 datoteke u nastavku ugrađene su u EXE. Pri pokretanju se raspakiraju u podmapu %TEMP%\.net\GromWallpaper. Kopije tekstova licenci dostupne su i u mapi licence u ZIP izdanju.

- [mpv](https://mpv.io/) putem [Endpne.LibMPV.Windows 0.41.0](https://www.nuget.org/packages/Endpne.LibMPV.Windows/0.41.0). Izdavač paketa navodi LGPL-2.1-or-later. Zasebna biblioteka libmpv-2.dll, [izvorni kod mpv](https://github.com/mpv-player/mpv/tree/v0.41.0), ui/licence/mpv-LGPL.txt.
- Microsoft .NET 10 i Windows Desktop. Tekstovi licenci nalaze se u ui/licence.
- Microsoft Edge WebView2 SDK. Tekstovi se nalaze u ui/WebView2-LICENSE.txt i ui/licence/WebView2-notices.txt.
- [Lucide](https://lucide.dev/) 0.468.0, ikone su u ui/icons.svg, uvjeti u ui/Lucide-LICENSE.txt.

Tehničke reference za [upravljanje memorijom WebView2](https://learn.microsoft.com/microsoft-edge/webview2/concepts/performance), [hardversko dekodiranje u mpv](https://mpv.io/manual/stable/) i [sloj radne površine Windowsa 11](https://github.com/lively-community/lively/issues/2074).
