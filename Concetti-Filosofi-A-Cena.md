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

# Enumerazioni
Le enumerazioni o enum, sono classi che definiscono un insieme limitato e constante di valori prefissati.

Per esempio:

    enum Rango
    {
        SOLDATO,
        SERGENTE,
        CAPITANO
    }

Notare come le costanti si debbano dichiarare separate con virgole. Possiamo riferirci ad esse in questo modo: `Rango a = Rango.SOLDATO;`

Dopo aver dichiarato l'enum, possiamo controllare i valori corrispondenti con uno switch:

    Rango a = Rango.SOLDATO;

    switch(a){
        case SOLDATO:
            System.out.println("Soldato dice ciao!");
            break;
        case SERGENTE:
            System.out.println("Sergente dice buondì!");
            break;
        case CAPITANO:
            System.out.println("Capitano dice Buongiorno!");
            break;
    }
    //Il codice stamperà "Soldato dice ciao!"

Le enum andrebbero usate specialmente quando una variabile (specialmente in caso di paramentri di metodi) può avere solo un definito range di valori possibili, in modo da rendere il codice più leggibile ed evitare possibili errori nell'inserimento manuale dei valori in fase di scrittura.

Nel codice dei filosofi a cena l'implementazione di questo concetto è la seguente:

    public enum Azione {
            // ognuna di queste dichiarazioni invoca il costruttore (che in questo caso assegna il valore passato come     argomento
            // e' come se ognuno di queste COSTANTI fossero degli oggetti della classe enum...
            PENSA                   (0),  // dopo tutto per questo che e' chiamato filosofo
            vuolePRENDEREforchette  (1),  // questi filosofi mangiano solo se hanno due forchette in mano (sembrano mio figlio di 21 mesi...)
            ASPETTAforchette        (2),  // se tutte e due le forchette non sono disponibili aspettano che qualcuno finisca di mangiare
            MANGIA                  (3),  // dopo tutto e' un filosofo mangione
            seNEandatoVIA           (4);  // una volta sazio e' ora di andare a farsi una pennichella dopo tutto quel pensare....

            private final int idx;      // per ogni COSTANTE c'e' una varibile "idx"
        
            //costruttore
            private Azione (int idx) {
                this.idx = idx;
            }

ed il controllo con lo switch:

    switch (STAfacendo){

                case PENSA:
                    
                    // filosofo ci pensa un po' su... ma non troppo 100ms
                    try { TimeUnit.MILLISECONDS.sleep(100); } catch (InterruptedException e) {}
                    
                    // adesso e' ora di mangiare!
                    STAfacendo = Tavola.Azione.vuolePRENDEREforchette;
                    break;

                case vuolePRENDEREforchette:

                    // il filosofo vuole prendere sia la forchetta alla sua sinistra che alla sua destra
                    if (tavolo.prendiFORCHETTE(id)) {
                    // se disponibili prende entrambi
                        System.out.println("F[" + id + "] ha PRESO le forchette");
                        STAfacendo = Tavola.Azione.MANGIA;
                    } else {
                        // se entrambe forchette non sono disponibili
                        // non ne prende nessuna e si mette ad aspettare
                        System.out.println("F[" + id + "] NON ha trovato almeno una delle forchette");
                        STAfacendo = Tavola.Azione.ASPETTAforchette;
                    }
                    break;

                case ASPETTAforchette:
                    // si mette ad aspettare che quelli che stanno mangiando finiscano e lo avvertano
                    tavolo.aspettaFORCHETTE();
                    STAfacendo = Tavola.Azione.vuolePRENDEREforchette;
                    break;

                case MANGIA:

                    // ci mettono piu' a mangiare che a pensare.... che strani filosofi...
                    try { TimeUnit.MILLISECONDS.sleep(200); } catch (InterruptedException e) {}

                    // ha finito di mangiare
                    mangiato++;
                    System.out.println("F[" + id + "] ha FINITO di MANGIARE la portata N. " + mangiato);
                    tavolo.posaFORCHETTE(id);

                    // siamo in italia... almeno 3 portate...
                    if(mangiato == 3) { 
                        //anche il dolce era buono... ora di andare a fare la pennichella
                        STAfacendo = Tavola.Azione.seNEandatoVIA;
                        System.out.println("F[" + id + "] si ALZA da TAVOLA");
                    } // finalmente sazio!  Filosofo si alza...
                    else { STAfacendo = Tavola.Azione.PENSA; } // non ancora sazio... rimane a tavola
                    break;

                default:
                    System.out.println("ERROR: non mi dovrei trovare qui MAI!!");
                    return;

            }