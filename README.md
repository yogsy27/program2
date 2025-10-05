#include <iostream>

using namespace std;

int hijau = 20;
int kuning = 3;
int merah = 80;
int rusak = 44;
int siklus = hijau + kuning + merah;

int main(){
    int Tes;
    cin>>Tes;
    int kunci = (Tes - rusak) % siklus;
    if (Tes < 0)
    {cout<< " tidak boleh memasukkan 0";}   
    else if (Tes <= rusak)
    {cout<< "tak bisa ditentukan"<<endl;}   
    else if (kunci<= kuning)
    {cout<<"warnanya adalah kuning";}
    else if (kunci> kuning && kunci<= (kuning+ merah))
    {cout<<"warnanya merah";}
    else if (kunci > (kuning + merah) && kunci <= siklus)
    {cout<< "warnanya hijau";}
    return 0;
}
