# Minigame SFX instructions

## Steps to Setup
1. Add GameSFX script to GameObject
2. Add AudioSource to GameObject
3. Increase the size of the GameSFX array to the number of sounds you will need to play
4. Add audio clips to array slots, noting their position in the array (denoted by the element number i.e. Element 0 is array item 0)
5. Open a relevant script where you want to activate the playing of a sound
6. Add a variable (for example 'gameSFX') of the GameSFX type, and add the GameSFX item to it, either by dragging it in through the editor, or by adding it with GetComponent<GameSFX>.
7. Use the methods PlaySound() or PlaySoundWait() of your GameSFX variable to play a sound in your script where you want.

# Function Descriptions

* **PlaySound(int soundNum):** Use this when you just need to play a sound and need no volume adjustment
* **PlaySound(int soundNum, float vol):** Use this when you need to play a sound and adjust its volume
* **PlaySoundWait(int soundNum, float waitTime):** Use this when you need to offset the sound effect by an amount of time determined by waitTime.
* **PlaySoundWait(int soundNum, float vol, float waitTime):** use in the same situation as the other PlaySoundWait, but when you need to adjust the volume of the sound. 