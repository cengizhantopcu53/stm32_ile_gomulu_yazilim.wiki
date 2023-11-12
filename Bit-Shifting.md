## Teori
Bilgi edinmek için https://stackoverflow.com/questions/4058339/what-is-0xff-and-why-is-itshifted-24-times , https://www.javatpoint.com/java-and-0xff-example ,
https://mkyong.com/java/java-and-0xff-example/ linkleri inceleyebiliriz. <br><br>

## Kod Kısmı
Örnek için gps koordinatlarını örnek alacağız. <br>

Önce sayıyı tam ve ondalıklı sayı olarak ikiye ayırmamız gerekir. <br>
<img src="https://github.com/cengizhantopcu53/stm32_ile_gomulu_yazilim/assets/64609951/44d1f13a-df30-4e33-9e3a-2fd2cf254089" width="300"> <br> 

Bu sayının ondalıklı kısmını 8 bitlik 4 parçaya ayırmak için sağa kaydırma yapıyoruz. <br>
<img src="https://github.com/cengizhantopcu53/stm32_ile_gomulu_yazilim/assets/64609951/9c5fad34-cfb8-4058-a526-1e0704f13c1c" width="300"> <br>

Bu sayının ondalıklı kısmını 8 bitlik 4 parçasını birleştirmek için sola kaydırma yapıyoruz. <br>
<img src="https://github.com/cengizhantopcu53/stm32_ile_gomulu_yazilim/assets/64609951/235ad1b3-f500-4151-9ff8-72c56753324f" width="300"> <br>

Örnek için 28.85559632 sayısını ele aldık.. <br>
<img src="https://github.com/cengizhantopcu53/stm32_ile_gomulu_yazilim/assets/64609951/127987d3-7357-4779-bfd6-db0e294f3a4f" width="400"> <br>
<img src="https://github.com/cengizhantopcu53/stm32_ile_gomulu_yazilim/assets/64609951/0a15f03f-31dc-4c21-b7c0-f48469dcceff" width="400"> 

```c
uint8_t buffer[5];

float sayi;

uint16_t tx_sayi_tam;

int tx_sayi_virgul = 0;

int tx_sayi_tam_1,tx_sayi_virgul_1;

uint8_t rx_sayi_tam;
uint32_t rx_sayi_virgul;

int main(void)
{
  while (1)
  {

	  sayi=28.85559632;

	  tx_sayi_tam = sayi;

	  tx_sayi_tam_1   = sayi*10000000;
	  tx_sayi_virgul_1 = tx_sayi_tam*10000000;
	  tx_sayi_virgul=tx_sayi_tam_1-tx_sayi_virgul_1;
	  tx_sayi_virgul=tx_sayi_virgul/10;

	  //Right Shifting
	  buffer[0] = tx_sayi_tam;
	  buffer[1] = ((tx_sayi_virgul >> 24) & 0xFF);
	  buffer[2] = ((tx_sayi_virgul >> 16) & 0xFF);
	  buffer[3] = ((tx_sayi_virgul >> 8 ) & 0xFF);
	  buffer[4] = (tx_sayi_virgul & 0xFF);

	  //Left Shifting
	  rx_sayi_tam     = 0xFF & (buffer[0]);
	  rx_sayi_virgul |= (uint32_t) buffer[1] << 24;
	  rx_sayi_virgul |= (uint32_t) buffer[2] << 16;
	  rx_sayi_virgul |= (uint32_t) buffer[3] << 8;
	  rx_sayi_virgul |= (uint32_t) buffer[4];
  }
}
``` 