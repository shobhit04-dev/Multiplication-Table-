// Paste the code in Visual Studio Code and run it in terminal
    
    
    
    #include<iostream>

    using namespace std;

    int main(){
        cout<<"Enter number for multiplication table:"<<endl;
        int num;
        cin>>num;
int i= 1;
 do{
    cout<<num<<"x"<<i<<"="<<num*i<<endl;
    i++;
 }while(i<=20);   
        return 0;
    }
