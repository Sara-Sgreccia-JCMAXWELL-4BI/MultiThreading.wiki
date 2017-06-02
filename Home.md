# MULTITHREADING
Da questo primo esercizio ho capito cos'è un _THREAD_ e come eseguire delle operazioni su di esso. Inoltre ho imparato a generare dei numeri random compresi tra due estremi in java.
<p>Nel secondo esercizio ho inserito la classe monitor dalla quale ho capito meglio il concetto di come gestirla e come interagiscono con i thread. Infine ho appreso l'utilizzo del metodo synchronized che vuol dire chiudere l'accesso a una risorsa se quest'ultima è già ceduta ad un altro thread.
<p>Infine nel terzo esercizio ho imparato cos'è la funzione wait(), cosa sono le funzioni notify() e notifyAll() e cos'è una variabile enum.

# Concetti appresi:
<p>-thread;
<p>-numeri random compresi tra due estremi;
<p>-monitor;
<p>-metodo synchronized;
<p>-funzione wait();
<p>-funzioni notify() e notifyAll();
<p>-variabile enum.

# Thread 
Un _THREAD_ è un sottoprogramma all'interno di un programma principale, che può essere eseguito contemporaneamente ad esso.

# Monitor 
I MONITOR sono oggetti che controllano come interagiscono i thread e contengono le variabili condivise dai thread.

# Metodo SYNCHRONIZED
I metodi del monitor che danno accesso alle variabili condivise saranno dette critiche e saranno contraddistinte dalla parola-chiave SYNCHRONIZED.
<p>La parola SYNCHRONIZED definisce il metodo come metodo fondamentale per il funzionamento del sistema operativo.

# Operazioni thread
Comandi eseguibili dal thread:
  1. *.start() serve per avviare il thread;
  2. *.join() serve per mettere in attesa il programma finché il thread non finisce la sua esecuzione;
  3. *.interrupt() serve per interrompere  l'esecuzione di un thread;  
  4.  TimeUnit.MILLISECONDS.sleep(tempo) serve per interrompere momentaneamente il thread per il tempo tra parentesi.

# Numeri random compresi tra due estremi 
Per generare numeri casuali è necessario importare la classe Random e inserire le seguenti istruzioni: 
<p>Random random = new Random();
<p>int j = nMin;
<p>int n = nMax-j;
<p>int v = random.nextInt(n)+j;

# Funzione wait()
Il wait() mette il thread corrente in attesa che qualche altro thread chiami i metodi notify o notifyAll sullo stesso oggetto. Wait è un metodo bloccante, e come tutti i metodi bloccanti solleva l’eccezione InterruptedException se interrotto. Quando viene chiamato la funzione wait su un thread, la JVM sospende il metodo e lo aggiunge alla coda d’attesa di thread.

# Funzioni notify() e notifyAll()
La funzione notify() chiama quello che ha chiamato in wait per ultimo.
<p>Mentre la funzione notifyAll() risveglia tutti i thread in attesa. 
<p>Entrambi i metodi possono essere chiamati su un oggetto x solo se il thread corrente detiene il mutex di x; in caso contrario lanceranno un’eccezione a runtime.
<p>La classe mutex serve per garantire la mutua esclusione.

# Variabile enum
Le variabili di tipo Enum o enumerative rispondono all'esigenza, nel linguaggio Java, di disporre di classi che possono assumere un insieme limitato di valori costanti. Questo tipo di variabile serve a rappresentare insiemi ristretti di valori.

# Risultato Esercizio1
![](https://github.com/Sara-Sgreccia-JCMAXWELL-4BI/MultiThreading/blob/master/Risultato%20esercizio.PNG?raw=true)

# Risultato Esercizio2
Usando il metodo synchronized ho ottenuto il seguente risultato:

![](https://github.com/Sara-Sgreccia-JCMAXWELL-4BI/MultiThreading/blob/master/Risultato%20esercizio%202.PNG)

Togliendo il metodo synchronized ho ottenuto il seguente risultato:

![](https://github.com/Sara-Sgreccia-JCMAXWELL-4BI/MultiThreading/blob/master/Risultato%20esercizio%202%20senza%20metodo%20synchronized.PNG)

Nei due risultati notiamo che usando il metodo synchronized si riesce a calcolare il punteggio, mentre togliendo il metodo synchronized si verificano conflitti e quindi il punteggio non viene calcolato correttamente.
