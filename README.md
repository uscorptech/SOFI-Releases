# SOFI - Uscorp Tech

Assistente Windows con modelli locali oppure il proprio ChatGPT, ambiente di programmazione e client Windows / Android.

[Pagina ufficiale e requisiti](https://www.uscorp.it/sofi/) · [Download e release](https://github.com/uscorptech/SOFI-Releases/releases) · [Guida](https://www.uscorp.it/aggiornamenti/sofi/SOFI-Guida.html)

Versioni: Desktop/server **3.3.2**, client Windows **3.0.2**, Android **1.9.1**.

La S ha un bordo ocra più visibile. Il setup Windows richiede i privilegi di amministratore all’apertura e mostra lo stato dei download, la verifica dei file e la ripresa della configurazione.

Su Windows, a ogni avvio SOFI chiede se aprire Tailscale e LM Studio quando sono installati e chiusi. Puoi scegliere separatamente per ciascuna app.

ChatGPT è la modalità iniziale. Il collegamento dell’account è facoltativo e si può configurare dal setup Windows. In Online, la ricerca web è automatica. Il client Windows e Android possono usare ChatGPT direttamente. La modalità Locale tramite server richiede Tailscale. Le app includono ricerca nelle chat, strumenti personali, promemoria e backup. I pannelli Windows distinguono la versione installata da quella del canale.

Android può usare il proprio ChatGPT direttamente, anche con PC spento, con credenziali e chat cifrate sul telefono. Le chat si sincronizzano al server associato quando è raggiungibile e l’app è aperta; il proprietario del server può leggerle. Le credenziali ChatGPT del telefono non sono trasferite.

Solo Online Windows: Windows 11 x64, 8 GB RAM, 8 GB liberi e Internet, nessuna GPU dedicata o LM Studio obbligatori. Modelli e funzioni dipendono dal proprio account ChatGPT. Locale: CPU AVX2, NVIDIA RTX 12 GB, 32 GB RAM (64 GB per 31B), SSD 80 GB liberi; consigliati 64 GB RAM, GPU 24 GB e 120 GB liberi. Client Windows: Win11 x64 / 8 GB RAM, account ChatGPT o server autorizzato; Android 8+.

Il setup scarica LM Studio e i modelli dalle fonti ufficiali solo quando selezionati; i manifest fissano revisioni e impronte. Canali interni firmati su uscorp.it. Le compilazioni Windows non hanno firma Authenticode. Accessi, UAC, CAPTCHA e verifiche Windows restano manuali.

Non sono inclusi dati personali, cronologie, pesi, file di collegamento o chiavi private. I progetti del client Windows restano sul client e sono trasferibili su richiesta. Tailscale è necessario per la modalità tramite server, con autorizzazioni personali.

© 2026 Uscorp Tech. Ideazione e sviluppo: Umberto Selva. Diritti e licenze dei componenti terzi restano distinti.

Nuova identità visiva: S geometrica antracite bordata ocra, fondo sfumato verde acqua. La stessa icona è usata da Desktop/server, client Windows, Android e installer.
