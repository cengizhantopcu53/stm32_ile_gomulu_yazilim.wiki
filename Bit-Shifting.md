# Bit Shifting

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
/* Includes ------------------------------------------------------------------*/
#include "main.h"

/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */

/* USER CODE END Includes */

/* Private typedef -----------------------------------------------------------*/
/* USER CODE BEGIN PTD */

/* USER CODE END PTD */

/* Private define ------------------------------------------------------------*/
/* USER CODE BEGIN PD */
/* USER CODE END PD */

/* Private macro -------------------------------------------------------------*/
/* USER CODE BEGIN PM */

/* USER CODE END PM */

/* Private variables ---------------------------------------------------------*/

/* USER CODE BEGIN PV */

/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
/* USER CODE BEGIN PFP */

/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/
/* USER CODE BEGIN 0 */
uint8_t buffer[5];

float sayi;

uint16_t tx_sayi_tam;

int tx_sayi_virgul = 0;

int tx_sayi_tam_1,tx_sayi_virgul_1;

uint8_t rx_sayi_tam;
uint32_t rx_sayi_virgul;
/* USER CODE END 0 */

/**
  * @brief  The application entry point.
  * @retval int
  */
int main(void)
{
  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  /* MCU Configuration--------------------------------------------------------*/

  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */

  /* USER CODE END Init */

  /* Configure the system clock */
  SystemClock_Config();

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  /* USER CODE BEGIN 2 */

  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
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
  /* USER CODE END 3 */
}
``` 