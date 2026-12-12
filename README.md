# Crisp Space Cleaning

Render serves the static export in `site/` from the `render-release` branch in the Crisps workspace.

The account page at `/account/` embeds the tenant’s official customer login with registration and password recovery. After authentication BookingKoala opens the hosted customer dashboard in the same tab. Customers find issued invoices under **Your Info & Billing → Invoices**. Card acceptance requires a connected merchant processor in BookingKoala.

The home booking page at `/book/` embeds Crisp Space’s BookingKoala Home Cleaning Form 2. Its package finder matches the serviced rooms and heated area to the native checkout packages. The general home, commercial and vacation rental inquiry pages at `/quote/`, `/commercial-quote/` and `/turnover-quote/` connect to the tenant’s Inquiry Form. Customers can also open each form directly in BookingKoala.
