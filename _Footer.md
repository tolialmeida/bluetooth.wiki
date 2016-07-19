NRF51 dk configuration

1. download: gcc-arm-none-eabi-4_9(compile),  nrf5 dk (examples and makefile to compile), nrfjprog (hex file to upload), Jlink from segger (upload to nrf51), the cuestion is nrfjprog need??????. I trie only with JlinkEXe but there are problem because is posible need a SXXX softdevice. To view a USB nRF5 there to be root/permised.After that export $PATH every one: for example
export PATH=$PATH:/home/toli/Escritorio/mergehex  (you can put this permanely for do not make more).

2. Compile the example into p.ej s130/pca10028/armgcc/ make: there are a dir  _build and into it there is a name.hex.

3. Go to _build and like root should do: (softdevice that you need (should there are in this dir) and aplication name.hex ---> merge_name is result mergehex)
 * mergehex -m %SOFTDEVICE_NAME% %APP_NAME% -o %MERGE_NAME% 
 * nrfjprog --recover -f NRF51
 * nrfjprog --program %MERGE_NAME% --verify --chiperase -f NRF51
 * nrfjprog --rbp ALL -f NRF51
 * nrfjprog -r -f NRF51

4. All this command can put into a script---> you only need execute a script