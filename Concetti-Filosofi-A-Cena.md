I concetti che verranno esposti in questa pagina sono i seguenti:

* Spiegazione del problema

* Il metodo wait()

* Il metodo notify()

* Il metodo notifyAll()

* Enumerazioni

# Spiegazione del problema
Ci sono 5 filosofi che si ritrovano a cena. Essi hanno un piatto ed una forchetta a testa, ma per mangiare hanno bisogno per forza di due forchette entrando così in competizione con i due filosofi che siedono ai suoi lati. Ciò vuol dire che non ci sono abbastanza forchette per tutti quanti, quindi per poter mangiare, quelli a cui mancano forchette devono per forza aspettare che gli altri posino prima le loro così le forchette saranno nuovamente disponibili.
I filosofi alternano i periodi in cui mangiano a quelli in cui pensano, in questo modo mentre mangiano prenderanno prenderanno due forchette (rendendo così impossibile che tutti riescano a mangiare contemporaneamente), mentre quando hanno finito la portata si mettono a pensare rendendo le forchette che stavano usando disponibili ai filosofi ai lati.

# Il metodo wait()
Il metodo wait() sospende il thread su cui viene invocato e rilascia il lock del metodo sinchronized in attesa di una notifica. Il thread quindi permetterà ad un altro thread di accedere al metodo sinchronized finchè non riceverà una notifica dai metodi notify() o notifyAll().
Questo metodo deve essere invocato all'interno di un metodo o blocco sincronizzato.

Esempio:

    public synchronized void aspettaFORCHETTE() {
            try {
                wait(); //si mette in attesa che qualcuno al tavolo finisca di usare le forchette
            } catch (InterruptedException ex) {
                Logger.getLogger(Tavola.class.getName()).log(Level.SEVERE, null, ex);
            }
            // qualcuno al tavolo ha smesso di usare le forchette e il filosofo esce dall'attesa    
    }

# Il metodo notify()
Il metodo notify() risveglia un thread precedentemente sospeso con il metodo wait() per consentirgli di proseguire con la sua esecuzione.
Purtroppo non è possibile scegliere quale thread risvegliare poichè questa scelta avviene casualmente in modo automatico.
Questo metodo deve essere invocato all'interno di un metodo o blocco sincronizzato.

Esempio:

    public synchronized void RisvegliaThread()
    {
	    //codice..
	    notify();
    }

# Il metodo notifyAll()
Il metodo notifyAll(), diversamente dal metodo notify(), risveglia TUTTI i threads in attesa. È bene tenere conto che si potrebbero risvegliare anche threads non utili ai nostri scopi.
Questo metodo deve essere invocato all'interno di un metodo o blocco sincronizzato.

Esempio:

    public synchronized void posaFORCHETTE (int Sinistra) {
            int Destra = Sinistra + 1;
            
            if (Destra == posti) {
                Destra = 0;
            }
        
            // filosofo ripone le forchette sul tavolo
            forchetta[Sinistra] = true; //posa la forchetta Sinistra
            forchetta[Destra] = true; //posa la forchetta Destra
        
            // System.out.println("F[" + Sinistra + "]: HA FINITO DI MANGIARE");
            // notifica a tutti i filosofi in attesa che lui ha riposto le forchette sul tavolo e quindi sono nuovamente disponibili (collaborazione)
            notifyAll();
        }
