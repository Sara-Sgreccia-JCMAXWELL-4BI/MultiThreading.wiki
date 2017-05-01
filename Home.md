# MULTITHREADING
Da questo esercizio ho capito cos'è un _THREAD_ e come eseguire delle operazioni su di esso.
<p>Inoltre ho imparato a generare dei numeri random compresi tra due estremi in java.

# Thread 
Un _THREAD_ è un sottoprogramma all'interno di un programma principale, che può essere eseguito contemporaneamente ad esso.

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

# Risultato Esercizio 
![](https://github.com/Sara-Sgreccia-JCMAXWELL-4BI/MultiThreading/blob/master/Risultato%20esercizio.PNG?raw=true)