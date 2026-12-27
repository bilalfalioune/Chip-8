# CHIP-8 Maschine 

## Speicher 

-> Der Specher ist 4kB groß (4096 bytes), der Register kann nur 12  bits (4096   adressen) Verarbeiten. 

-> Der Speicher ist writeable, Spiele verändern den Speicher

-> ROMs sind programme die ReadOnlyMemory sind

-> Es gibt voon 000 (0) bis 1FF(4095)
	Davon sind die ersten 512 bytes für den Interpreter, die sollte nicht angefasst werden. 0x000 bis 0xFFF

Die meißten Programme starten ab 0x200 (512) und andere ab 0x600 (1536)

**Memory** **Map:**  
+---------------+= 0xFFF (4095) End of Chip-8 RAM  
|               |  
|               |  
|               |  
|               |  
|               |  
| 0x200 to 0xFFF|  
|     Chip-8    |  
| Program / Data|  
|     Space     |  
|               |  
|               |  
|               |  
+- - - - - - - -+= 0x600 (1536) Start of ETI 660 Chip-8 programs  
|               |  
|               |  
|               |  
+---------------+= 0x200 (512) Start of most Chip-8 programs  
| 0x000 to 0x1FF|  
| Reserved for    zwi |  
|  interpreter       |  
+---------------+= 0x000 (0) Start of Chip-8 RAM


## Register 
## Display
## Timer
## Stack #
## Eingabe

