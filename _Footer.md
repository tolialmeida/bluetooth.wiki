NRF51 dk configuration

1. download: gcc-arm-none-eabi-4_9(compile),  nrf5 dk (examples and makefile to compile), nrfjprog (hex file to upload), Jlink from segger (upload to nrf51), the cuestion is nrfjprog need??????. I trie only with JlinkEXe but there are problem because is posible need a SXXX softdevice. To view a USB nRF5 there to be root/permised.After that export $PATH every one: for example
export PATH=$PATH:/home/toli/Escritorio/mergehex  (you can put this permanely for do not make more).

2. Go to the example and Compile it p.ej:
         s130/pca10028/armgcc/ make: this generate a name.hex into dir  _build 

3. You need put into _build dir the softdevice that you need

4. Go to _build and like root should do:
 * mergehex -m %SOFTDEVICE_NAME% %APP_NAME% -o %MERGE_NAME%
                where Merge_name is name out, app_name is name.hex after the make 
 * nrfjprog --recover -f NRF51
 * nrfjprog --program %MERGE_NAME% --verify --chiperase -f NRF51
 * nrfjprog --rbp ALL -f NRF51
 * nrfjprog -r -f NRF51

4. All this command can put into a script---> you only need execute a script