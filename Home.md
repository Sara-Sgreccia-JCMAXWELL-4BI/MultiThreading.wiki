# MULTITHREADING
Da questo esercizio ho capito cos'è un _THREAD_ e come eseguire delle operazioni su di esso. Inoltre ho imparato a generare dei numeri random compresi tra due estremi in java. Continuando l'esercizio ho inserito la classe monitor dalla quale ho capito meglio il concetto di come gestirla e come interagiscono con i thread. Infine ho appreso l'utilizzo del metodo synchronized che vuol dire chiudere l'accesso a una risorsa se quest'ultima è già ceduta ad un altro thread.

# Concetti appresi:
<p>-thread;
<p>-numeri random compresi tra due estremi;
<p>-monitor;
<p>-metodo synchronized.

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

# Risultato Esercizio1
![](https://github.com/Sara-Sgreccia-JCMAXWELL-4BI/MultiThreading/blob/master/Risultato%20esercizio.PNG?raw=true)

# Risultato Esercizio2
Usando il metodo synchronized ho ottenuto il seguente risultato:

![](https://github.com/Sara-Sgreccia-JCMAXWELL-4BI/MultiThreading/blob/master/Risultato%20esercizio%202.PNG)

Togliendo il metodo synchronized ho ottenuto il seguente risultato:

![](https://github.com/Sara-Sgreccia-JCMAXWELL-4BI/MultiThreading/blob/master/Risultato%20esercizio%202%20senza%20metodo%20synchronized.PNG)

Nei due risultati notiamo che usando il metodo synchronized si riesce a calcolare il punteggio, mentre togliendo il metodo synchronized si verificano conflitti e quindi il punteggio non viene calcolato correttamente.
