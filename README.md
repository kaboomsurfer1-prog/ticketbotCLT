# Bot Ticket - Discord Romanesc

Bot de ticket pentru server Discord romanesc.

## Ce face

- Trimite automat mesajul de ticket in canalul configurat.
- Buton: `Creează Ticket`.
- Cand un user apasa butonul, botul ii cere ID-ul din joc.
- Creeaza un canal privat `ticket-suport-user`.
- Fiecare user poate avea doar 1 ticket deschis.
- Staff-ul vede ticketul, dar scrie doar dupa ce apasa `Preia Ticket`.
- Ticketul poate fi inchis de staff-ul care l-a preluat sau de rolul autorizat.
- La inchidere, canalul se sterge automat.
- Dupa un redeploy pe Railway, botul reface singur ticketurile deschise din canalele Discord (inclusiv cine le-a preluat).

## Variabile Railway

```env
DISCORD_TOKEN=token_bot_ticket
TICKET_PANEL_CHANNEL_ID=1516534368225591386
TICKET_SUPPORT_ROLE_ID=1505906083812737134
TICKET_CLOSE_ROLE_ID=1516627835538903140
TICKET_CATEGORY_ID=0
TICKET_CHANNEL_PREFIX=ticket-suport
TICKET_DELETE_DELAY=5
NIXPACKS_PYTHON_VERSION=3.11
```

## Roluri

- Rol care vede si scrie in ticketuri: `1505906083812737134`
- Rol care poate inchide orice ticket (`Ticket terminat`): `1516627835538903140`
- In plus, staff-ul care a preluat un ticket il poate inchide si el.

## Permisiuni bot

Recomandat: Administrator.

Sau minim:

- View Channels
- Send Messages
- Read Message History
- Manage Channels
- Manage Messages
- Use Slash Commands
- Attach Files
- Embed Links

## Developer Portal

Activeaza:

- Server Members Intent

## Comenzi

- `/ticket_setup`
- `/ticket_status`
