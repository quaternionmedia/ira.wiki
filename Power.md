### **- - - WARNING - - -**
*This setup involves multiple separate (but interconnected) circuits, presumably plugged into other electrically separate and more complex circuits. Follow all electrical safety procedures and double check ALL CONNECTIONS, EVERY TIME!*

### Power
- **Connect all grounds together** - ensure every circuit has a clear path to ground, including all power suppl[y|ies] used for LEDs as well as the grounds of all Arduino power supplies.
- Power all pixels using adequately sized power supplies. Each pixel consumes 60mW at full brightness, so each 300 pixel strand will draw at least 18A of power.
- Rapidly changing brightness for a large number of lights can create a substantial power supply dip, especially in lower quality power supplies which can cause unpredictable behaviors with the lights, or worse errors in the system.
- Use a separate, dedicated power supply for the Arduino[s] than for the LEDs to avoid
- Always TEST all lights thoroughly BEFORE installing them!
