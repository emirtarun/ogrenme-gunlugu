# C++ if-else Karar Yapısı

## Nerede karşılaştım?
C++ programlama temellerini öğrenirken, kullanıcının girdiği bir değere göre programın farklı çıktılar vermesini sağlamak istediğimde karşılaştım.

## Ne öğrendim?
if-else yapısı, belirli bir koşulun doğru (true) olup olmadığını kontrol eder. Koşul doğruysa if bloğundaki kodlar, yanlışsa else bloğundaki kodlar çalışır.

## Örnek
```cpp
#include <iostream>
using namespace std;

int main() {
    int notDegeri = 65;

    if (notDegeri >= 50) {
        cout << "Dersten gectiniz." << endl;
    } else {
        cout << "Dersten kaldiniz." << endl;
    }
    return 0;
}
```

## Kaynak
C++ Control Structures - cplusplus.com
