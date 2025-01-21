<html><body>
<!--StartFragment--><html><head></head><body><h1>Naming Conventions</h1>
<p>This document outlines the naming conventions used for variables, function blocks (FB), and constants in the Sysmac Studio library. Consistent naming ensures clarity, readability, and ease of maintenance.</p>
<h2>General Rules</h2>
<ul>
<li><strong>PascalCase</strong> is used for Function Block I/O and Function Block names.</li>
<li><strong>camelCase</strong> is used for internal variables.</li>
<li><strong>Screaming_Snake_Case</strong> is used for constants.</li>
</ul>
<h3>Function Block I/O Naming</h3>
<ul>
<li>Inputs, outputs, and in-out variables of function blocks must follow the PascalCase convention.</li>
<li>Example:
<ul>
<li><code>TemperatureSensor</code></li>
<li><code>MotorSpeed</code></li>
</ul>
</li>
</ul>
<h3>Internal Variable Naming</h3>
<ul>
<li>Internal variables should follow the camelCase convention to distinguish them from I/O variables.</li>
<li>Example:
<ul>
<li><code>currentTemperature</code></li>
<li><code>motorControlFlag</code></li>
</ul>
</li>
</ul>
<h3>Function Block Naming</h3>
<ul>
<li>Function blocks are named using PascalCase with underscores (<code>_</code>) to separate parts of the name. This format improves auto-completion and readability.</li>
<li>The structure of the name is:
<ul>
<li><strong>Object_Function_Description</strong></li>
</ul>
</li>
<li>Example:
<ul>
<li><code>Conveyor_Control_Start</code></li>
<li><code>Pump_Monitor_Status</code></li>
</ul>
</li>
</ul>
<h3>Constant Naming</h3>
<ul>
<li>Constants should use Screaming_Snake_Case for clear differentiation from other variables.</li>
<li>Example:
<ul>
<li><code>MAX_TEMPERATURE</code></li>
<li><code>DEFAULT_TIMEOUT</code></li>
</ul>
</li>
</ul>
<h2>Summary Table</h2>

Element | Convention | Example
-- | -- | --
FB I/O Variables | PascalCase | FlowRate, ValvePosition
Internal Variables | camelCase | currentFlow, isValveOpen
FB Names | PascalCase with _ | Sensor_Read_Temperature
Constants | Screaming_Snake_Case | MAX_PRESSURE, ERROR_CODE


<p>By adhering to these conventions, you ensure uniformity and improve collaboration within the development team.</p></body></html><!--EndFragment-->
</body>
</html>