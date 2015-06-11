#include<iostream>//PARA SALIDA Y ENTRADA Y OPERACIONES BASICAS
#include<fstream>//PARA LEER, ESCRIBIR,SOBREESCRIBIR,ELIMINAR ARCHIVOS
#include<string.h>//MANEJOS DE CARACTERES Y ARRAY
#include<stdlib.h>
#include<stdio.h>
#include<process.h>//presentacion salida de pantalla

using namespace std;

struct est1
{
	int num;
	struct est1 *sig;
	struct est1 *ant;
}e1;

struct est2
{
	int valor;
}e2;

int i=0;
int a = 0;
char entrada[100];
char entrada2[100];
char entrada3[100];
int opc=0;
bool salir = false;

//NODOS DECLARADOS

struct est1 *nodo=NULL;
struct est1 *nodo_ini=NULL;
struct est1 *nodo_aux=NULL;
struct est1 *nodo_aux1=NULL;
struct est1 *nodo_aux2=NULL;
struct est1 *nodo_aux3=NULL;
struct est1 *nodo_aux4=NULL;
struct est1 *nodo_aux5=NULL;
struct est1 *nodo1=NULL;
struct est1 *nodo_elim=NULL;
struct est1 *nodo2=NULL;
struct est1 *nodo_aux_der=NULL;
struct est1 *nodo_aux_izq=NULL;

//PROTOTIPOS DE LOS CASOS Y EL MENU
void cargar_datos();
void muestre1();
void muestre2();
void modificar();
void remplazar();
void eliminar();
void escape();
void menu();

//PROTOTIPOS DE DE LAS RESTRICCIONES

int restriccion();
int restriccion2();
int restriccion3();

//........................................................RESTICCION PARA EL MENU PRINCIPAL

int restriccion(int condicion)  
{
	//VARIABLES LOCALES
	
	int longitud = 0;
	int entradaValida = 0;
	bool error = false;
	
	do
	{
		error = false; 
		cin.getline (entrada, 100);
		longitud = strlen(entrada);
		
		if (longitud <= 0)
		{
			error = true;
		}
		

		for (int i=0; i < longitud; i++)
		{
			if ( entrada[i] < '0' || entrada[i] > '9') 
			{
				error = true;
			}
		}
		if (condicion == 1)
		{
			if ( atoi (entrada) > 7 || atoi (entrada) <= 0)
			{

				error = true;
			}
		}
		if (error)
		{
			cout << "USTED INTRODUJO UN VALOR INVALIDO, INTENTE DE NUEVO" << endl;
		}
		
		
		
	} while (error);

	entradaValida = atoi (entrada);
	
	return entradaValida;
}

//........................................................RESTICCION PARA LOS NUEVOS VALORES A INGRESAR A LA LISTA

int restriccion2()               
{
	//VARIABLES LOCALES
	
	int longitud2 = 0;
	int entradaValida2 = 0;
	bool error2 = false;
	
	do
	{
		error2 = false; 
		cin.getline (entrada2, 100);
		longitud2 = strlen(entrada2);
		
		if (longitud2 <= 0)
		{
			error2 = true;
		}
		

		for (int i=0; i < longitud2; i++)
		{
			if ( entrada2[i] < '0' || entrada2[i] > '9') 
			{
				error2 = true;
			}
		}
		
		if (error2)
		{
			cout << "USTED INTRODUJO UN VALOR INVALIDO, INTENTE DE NUEVO" << endl;
		}
		
		
		
	} while (error2);

	entradaValida2 = atoi (entrada2);
	
	return entradaValida2;
}

//........................................................RESTICCION PARA EL VALOR DEL NODO A ELIMINAR Y EL NODO A MOODIFICAR

int restriccion3(int condicion3)
{
	//VARIABLES LOCALES
	
	int longitud3 = 0;
	int entradaValida3 = 0;
	bool error3 = false;
	
	do
	{
		error3 = false; 
		cin.getline (entrada3, 100);
		longitud3 = strlen(entrada3);
		
		if (longitud3 <= 0)
		{
			error3 = true;
		}
		

		for (int i=0; i < longitud3; i++)
		{
			if ( entrada3[i] < '0' || entrada3[i] > '9') 
			{
				error3 = true;
			}
		}
		if (condicion3 == 1)
		{
			if ( atoi (entrada3) > a || atoi (entrada3) <= 0)
			{

				error3 = true;
			}
		}
		if (error3)
		{
			cout << "USTED INTRODUJO UN VALOR INVALIDO, INTENTE DE NUEVO" << endl;
		}
		
		
		
	} while (error3);

	entradaValida3 = atoi (entrada3);
	
	return entradaValida3;
}

//.................................................................................................FUNCION PARA CARGAR LOS DATOS DEL ARCHIVO

void cargar_datos()
{
	ifstream leer;
	leer.open("contenido.txt");
	while(!leer.eof())
	{
		leer >> e2.valor;
		if(nodo_ini == NULL)
		{
			nodo = new (est1);
			if(!leer.eof())
			{
			nodo->num = e2.valor;
			nodo->sig =NULL;
			nodo->ant =NULL;
			nodo_ini = nodo;
			nodo_aux = nodo;
			}
		}
		else
		{
			nodo = new (est1);
			if(!leer.eof())
			{
			nodo->num = e2.valor;
			nodo->sig = NULL;
			nodo->ant = nodo_aux;
			nodo_aux->sig = nodo;
			nodo_aux = nodo;
			}
		}
	}
	leer.close();
	cout<<"SU LISTA DOBLEMENTE ENLAZADA YA ESTA GENERADA YA PUEDE MANIPULAR LOS DATOS"<<endl;
	system("pause");
	system("cls");
	menu();
}

//..........................................................................................FUNCION PARA MOSTRAR DE IZQUIERDA A DERECHA

void muestre1()
{
	nodo_aux1 = nodo_ini;
	while(nodo_aux1 != NULL)
	{
		cout << nodo_aux1->num << " ";
		nodo_aux1 = nodo_aux1->sig;	
	}
	cout << endl;
	menu();
}

//.................................................................................FUNCION PARA MOSTRAR DE DERECHA A IZQUIERDA           

void muestre2()
{
	nodo_aux1 = nodo_aux;
	while(nodo_aux1 != NULL)
	{
		cout << nodo_aux1->num << " ";
		nodo_aux1 = nodo_aux1->ant;	
	}
	cout << endl;
	menu();
}

//.........FUNCION PARA EXTRAER EL VALOR DEL NODO QUE DESEAS Y RESPALDARLO CORRER LA LISTA A LA DERECHA E INSERTAR EN EL PRIMER NODO

void modificar()
{
	int busc=0;
	int nuevo = 0;
	a=0;
	int bandera = 0;
	nodo_aux4 = nodo_ini;
	while(nodo_aux4 != NULL)
	{
		a=a+1;
		nodo_aux4 = nodo_aux4->sig;
	}
	cout << "Ingrese el nodo que desea que su valor se elimine" << endl;
	busc=restriccion3(1);
	do
	{
		if(busc > a)
		{
			cout << "Ingrese el nodo que desea que su valor se elimine" << endl;
			bandera = 1;
		}
		else
		{
			nodo_aux1 = nodo_ini;
			while(nodo_aux1 != NULL)
			{
				for(i=1; i<(a+1); i++)
				{
					if(i==busc)
					{
						ofstream esc1;
						esc1.open("temporal_dato.txt", ios::app);
						e2.valor = nodo_aux1->num;
						esc1 << e2.valor << " ";
						esc1.close();
						nodo_aux2 = nodo_aux1;
						while(nodo_aux2 !=NULL)
						{
							if(nodo_aux2!= nodo_ini)
							{
								nodo_aux3 = nodo_aux1;
								nodo_aux3 = nodo_aux2 ->ant;
								nodo_aux2->num = nodo_aux3->num;
								nodo_aux2 = nodo_aux3;
							}
							if(nodo_aux2 == nodo_ini)
							{
								cout << "ingrese el nuevo valor del nodo" << endl;
								nuevo =restriccion2();
								nodo_ini->num = nuevo;
								nodo_aux2 = nodo_aux2->ant;
							}
						}
						nodo_aux1 = nodo_aux1->sig;
					}
					else
					{
						nodo_aux1 = nodo_aux1->sig;
					}
				}
			}
		}
	}
    while (bandera == 1);	
	menu();
}

//.......................................................................FUNCION  PARA ELIMINAR EL NODO QUE DESEAS, RESPALDARLO Y MODIFICAR               

void eliminar()
{
	int busc_nodo =0;
	a=0;
	int p = 0;
	int bandera2 = 0;
	nodo_aux4 = nodo_ini;
	while(nodo_aux4 != NULL)
	{
		a=a+1;
		nodo_aux4 = nodo_aux4->sig;
	}
	cout << "Ingrese el nodo que desea eliminar" << endl;
	busc_nodo=restriccion3(1);
	do
	{
		if(busc_nodo > a)
		{
			cout << "Ingrese el nodo que desea eliminar" << endl;
			bandera2 = 1;
		}
		if(nodo_ini->sig == NULL)
		{
			cout << " No puede eliminar este nodo, la lista quedara vacia" << endl;
		}
		else
		{
			nodo_aux1 = nodo_ini;
			while(nodo_aux1 != NULL)
			{
				p=p+1;
					if(p==busc_nodo)
					{
						ofstream esc2;
						esc2.open("nodos.txt", ios::app);
						e2.valor = nodo_aux1->num;
						esc2 << e2.valor << " ";
						esc2.close();
						if(p==1)
						{
							nodo_elim = nodo_aux1;
							nodo_ini = nodo_aux1->sig;
							nodo_aux1 = nodo_aux1->sig;
							nodo_ini->ant = NULL;
							delete(nodo_elim);
							break;
						}
						if(p==a)
						{
							nodo_elim = nodo_aux1;
							nodo_aux = nodo_aux1->ant;
							nodo_aux1 = nodo_aux1->sig;
							nodo_aux->sig = NULL;
							delete(nodo_elim);
						}
						else
						{
							nodo_elim = nodo_aux1;
							nodo1 = nodo_aux1->sig;
							nodo2 = nodo_aux1 ->ant;
							nodo2->sig = nodo1;
							nodo1->ant = nodo2;
							nodo_aux1 = nodo_aux1->sig;
							delete(nodo_elim);
						}		
					}
					else
					{
						nodo_aux1 = nodo_aux1->sig;
					}
			}
		}
	}
    while(bandera2 ==1);
menu();
}

//...........................................................FUNCION PARA  REMPLAZAR EL VALOR DEL NODO QUE DESEAS Y RESPALDARLO                 

void remplazar()
{
	int busc2=0;
	int nuevo2 = 0;
	a=0;
	int bandera3 = 0;
	nodo_aux4 = nodo_ini;
	while(nodo_aux4 != NULL)
	{
		a=a+1;
		nodo_aux4 = nodo_aux4->sig;
	}
	cout << "Ingrese el nodo que desea que su valor se cambie" << endl;
	busc2=restriccion3(1);
	do
	{
		if(busc2 > a)
		{
			cout << "Ingrese el nodo que desea que su valor se elimine" << endl;
			bandera3 = 1;
		}
		else
		{
			nodo_aux1 = nodo_ini;
			while(nodo_aux1 != NULL)
			{
				for(i=1; i<(a+1); i++)
				{
					if(i==busc2)
					{
						ofstream esc4;
						esc4.open("reemplazados.txt", ios::app);
						e2.valor=nodo_aux1->num;
						cout<<"ingrese el nuevo valor del nodo" << endl;
						nuevo2=restriccion2();
						nodo_aux1->num = nuevo2;
						esc4<<"Se modifico el nodo ("<<i<<") que tenia el valor: " << e2.valor << " y su nuevo valor es: " << nuevo2 << endl;
						esc4.close();
						nodo_aux1=nodo_aux1->sig;
					}
					else
					{
						nodo_aux1 = nodo_aux1->sig;
					}
				}
			}
		}
	}while (bandera3 == 1);
			
	menu();
}

//PARA SALIR DEL SISTEMAS O DEL MENU

void escape()
{
	system("exit");
}

//.................................................................................................FUNCION PARA ENTER A CASOS               

void casos(int valor)
{
	switch(valor)
	{
		case 1: 
             cargar_datos();
					  break;
		case 2: 
             muestre1();
					  break;
		case 3: 
             muestre2();
					  break;
		case 4: 
             modificar();
					  break;		
		case 5: 
             eliminar();
					  break;
		case 6: 
             remplazar();
                      break;
		case 7: 
             escape();
		              break;
	}
}

//.................................................................................................FUNCION DEL MENU DE OPCIONES                

void menu()
{
	do
	{
           	
		salir=false; 
		cout<<"                             SISTEMA MANIPULADOR DE DATOS                                                   "<<endl;
		cout<<"-------------------------------------------------------------------------------" <<endl;
		cout<<"Introduzca una opcion: "<<endl;
		cout<<"-------------------------------------------------------------------------------" <<endl;
		cout<<"1.-GENERAR LISTA DOBLEMENTE ENLAZADA DEL ARCHIVO CONTENIDO.TXT"<<endl;
		cout<<"-------------------------------------------------------------------------------"<<endl;
		cout<<"2.-MOSTRAR LISTA DOBLEMENTE ENLAZADA DE IZQUIERDA A DERECHA"<<endl;
		cout<<"-------------------------------------------------------------------------------"<<endl;
		cout<<"3-MOSTRAR LISTA DOBLEMENTE ENLAZADA DE DERECHA A IZQUIERDA"<<endl;
		cout<<"-------------------------------------------------------------------------------"<<endl;
		cout<<"4-EXTRAE EL VALOR DEL NODO QUE DESEAS,RESPALDALO EN EXTRAIDOS.TXT "<<endl;
		cout<<"-------------------------------------------------------------------------------"<<endl;
		cout<<"5-ELIMINA EL NODO QUE DESEA EN LA LISTA Y RESPALDALO EN NODOS"<<endl;
		cout<<"-------------------------------------------------------------------------------"<<endl;
		cout<<"6-REMPLAZA EL VALOR DEL NODO QUE DESEAS Y RESPALDALO EN REMPLAZADOS.TXT" << endl;
		cout<<"-------------------------------------------------------------------------------"<<endl;
		cout<<"7-SALIR DEL SISTEMA" << endl;
		cout<<"-------------------------------------------------------------------------------"<<endl;
		opc=restriccion(1);
		                   system("cls");
		                   if (opc==7)
                           {
			                   salir = true; 
	                       }                      
		                   else
		                   {
			               system("cls");
			               casos(opc);
		                   }
       }
       while(!salir);
 
}
//.................................................................................................FUNCION PRINCIPAL                         
int main()
{
	menu();
	return 0;
}
