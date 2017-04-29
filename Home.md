# MultiThreading
Il programma è basato sul concetto di MultiThreading, cioè l'esecuzione contemporanea di più codici.
I thread sono molto utili perchè ci permettono di fare due cose contemporaneamente, cosa che potrebbe sembrarci possibile anche con programmi single-thread ma in realtà non è così, poichè il MultiThreading ci apre nuovi mondi e infinite possibilità, ma solo se si sa come procedere in maniera corretta, vediamo come fare!
Per creare una classe basata sui Threads ci sono due modi:
- estendere la classe Threads
- implementare l'interfaccia Runnable
### Dire al thread cosa fare
Per definire le funzioni del thread e quindi "cosa fa", bisogna overridare il metodo run che la nostra classe erediterà dalla classe Thread o dall'interfaccia Runnable. Questo è possibile farlo scrivendo `@Override` prima della dichiarazione del run. 

### Avviare il thread
Per avviare un thread, ovvero per decidere il momento in cui deve partire, nel main bisogna richiamare il metodo `start()` sull'oggetto Thread. In questo modo l'esecuzione del codice del thread sarà contemporanea e parallela a quella del main.

### Attendere la terminazione di un thread
Il metodo `join()`, che bisogna richiamare su un oggetto della classe Thread, ferma il codice in cui viene richiamato e aspetta che il thread su cui è stato richiamato termini prima di proseguire all'istruzione successiva. Da ricordare però che lancia una InterruptedException, e quindi bisonga circondarlo con blocchi try-catch, scrivendo tra le parentesi del catch il tipo di eccezione (InterruptedException) ed il nome; ad esempio: `InterruptedException e`.
Utile per quando si ha necessità che un thread sia finito per eseguire le operazioni seguenti.

### Fermare temporaneamente l'esecuzione di un thread
Per fermare temporaneamente l'esecuzione di un thread, bisogna per prima cosa importare la classe java.util.concurrent.TimeUnit all'inizio del nostro codice. Es: `import java.util.concurrent.TimeUnit;`.
In seguito, nella procedura run del nostro thread, bisognerà aggiungere l'istruzione `TimeUnit.MILLISECONDS.sleep(time);` dove si andrà a sostituire "time" con il numero di millisecondi per cui desideriamo fermarne l'esecuzione.
Come con il metodo join(), anche questo causerà un InterruptedException, e quindi è necessario gestirla (handle) con opportuni blocchi try-catch, tali e quali a quelli della spiegazione del paragrafo precedente.

### Interrompere l'esecuzione di un thread
Per interrompere l'esecuzione di un thread, nel main bisogna richiamare il metodo interrupt() su un oggetto di tipo Thread. In seguito è necessario, nel void run del thread, controllare periodicamente se il thread ha deve essere interrotto utilizzando un controllo come quello che segue:
    
    if (Thread.interrupted()) {
          return;
    }

Questo ci permetterà di uscire dall'esecuzione del thread se a quest'ultimo viene richiesto (dal main) di interrompersi.

# Variabili statiche
Se dichiaro come attributo di un oggetto una variabile, quest'ultima sarà vincolata all'oggetto e quindi la stessa variabile potrebbe avere valori diversi se vincolata al singolo oggetto.
Per ovviare questo problema, possiamo usare la keyword `static`. Essa è utilizzata per dichiarare variabili non vincolandole al singolo oggetto bensì alla classe, dunque non dovremo più usare la notazione oggetto.variabile ma bensì classe.variabile.


# Numeri random
Per generare numeri random occorre importare la classe java.util.Random tramite il comando `import java.util.Random;`, creare un oggetto di tipo Random ed istanziarlo con 
`private Random rand = new Random();`
Fatto ciò si possono usare tutti i metodi disponibili nella classe Random (per vedere la lista in NetBeans basta scrivere un punto dopo il nome dell'oggetto Random e questa vi apparirà automaticamente, dovete solo scegliere quello giusto per voi!)
Per esempio, se voglio far ritornare un numero random di tipo intero, devo usare `rand.nextInt(MAX)`, dove MAX (ovviamente è da sostituire con un numero intero qualsiasi) sta per il massimo numero che verrà generato a partire da 0. Se voglio invece decidere anche il numero di partenza dovrò usare `rand.nextInt(MAX) + MIN` dove MIN stavolta sta a significare il numero minimo che può venire generato.

# Esempio di esecuzione

    Main Thread iniziata...
    <TIC> TIC: 10
    <TAC> TAC: 10
    <TOE> TOE: 10
    <TIC> TIC: 9
    <TOE> TOE: 9
    <TAC> TAC: 9
    <TIC> TIC: 8
    <TAC> TAC: 8
    <TOE> TOE: 8
    <TIC> TIC: 7
    <TOE> TOE: 7
    <TIC> TIC: 6
    <TAC> TAC: 7
    <TOE> TOE: 6
    <TIC> TIC: 5
    <TAC> TAC: 6
    <TOE> TOE: 5
    <TIC> TIC: 4
    <TIC> TIC: 3
    <TOE> TOE: 4
    <TAC> TAC: 5
    <TIC> TIC: 2
    <TOE> TOE: 3
    <TAC> TAC: 4
    <TIC> TIC: 1
    <TAC> TAC: 3
    <TOE> TOE: 2
    <TOE> TOE: 1
    <TAC> TAC: 2
    <TAC> TAC: 1
    Main Thread completata! tempo di esecuzione: 2703ms
    Punteggio: 5
Come è possibile notare, il thread TOE capita dopo il thread TAC per 5 volte, infatti il punteggio finale è di 5. Alla fine del programma, oltre a venir stampato il punteggio vi è anche un output del tempo di esecuzione totale.