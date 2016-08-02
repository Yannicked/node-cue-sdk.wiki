## Classes

<dl>
<dt><a href="#CueSDK">CueSDK</a></dt>
<dd><p>The main CueSDK class.</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><a href="#CorsairLedId">CorsairLedId</a> : <code>number</code></dt>
<dd><p>The id of a led on the keyboard</p>
</dd>
<dt><a href="#CorsairAccessMode">CorsairAccessMode</a> : <code>number</code></dt>
<dd><p>The access mode to be reported to the SDK.</p>
</dd>
<dt><a href="#CorsairError">CorsairError</a> : <code>number</code></dt>
<dd><p>A error code as reported by the SDK.</p>
</dd>
<dt><a href="#color">color</a> : <code>Array</code></dt>
<dd><p>A rgb color</p>
</dd>
<dt><a href="#CorsairLedColor">CorsairLedColor</a> : <code>Array</code></dt>
<dd><p>A rgb color with CorsairLedId included</p>
</dd>
<dt><a href="#CorsairLedPosition">CorsairLedPosition</a></dt>
<dd></dd>
<dt><a href="#CorsairProtocolDetails">CorsairProtocolDetails</a> : <code>Object</code></dt>
<dd><p>The protocol details as reported by the SDK.</p>
</dd>
<dt><a href="#setCallback">setCallback</a> : <code>function</code></dt>
<dd><p>This callback runs after the leds have been set asynchronously.</p>
</dd>
<dt><a href="#fadeCallback">fadeCallback</a> : <code>function</code></dt>
<dd><p>This callback runs after the leds have been faded asynchronously.</p>
</dd>
</dl>

<a name="CueSDK"></a>

## CueSDK
The main CueSDK class.

**Kind**: global class  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| this.details | <code>[CorsairProtocolDetails](#CorsairProtocolDetails)</code> | The protocol details as reported by the SDK. |
| this.lastError | <code>[CorsairError](#CorsairError)</code> | The last error as reported by the SDK. |
| this.fps | <code>number</code> | The frames-per-second for fading. |
| this.fadeType | <code>string</code> | The type of fading to be used. |


* [CueSDK](#CueSDK)
    * [new CueSDK([clear], [exclusive])](#new_CueSDK_new)
    * [.set(led, [callback], [ids])](#CueSDK+set)
    * [.setSync(a, [ids])](#CueSDK+setSync)
    * [.setIndividualSync(key, r, g, b, [ids])](#CueSDK+setIndividualSync)
    * [.setAsync(a, callback, [ids])](#CueSDK+setAsync)
    * [.setIndividualAsync(key, r, g, b, callback, [ids])](#CueSDK+setIndividualAsync)
    * [.fade(k, f, t, l, cb, [ids])](#CueSDK+fade)
    * [.fadeAsync(k, f, t, l, cb, [ids])](#CueSDK+fadeAsync)
    * [.fadeIndividualAsync(k, f, t, l, cb, [ids])](#CueSDK+fadeIndividualAsync)
    * [.clear()](#CueSDK+clear)
    * [.getLeds()](#CueSDK+getLeds) ⇒ <code>[Array.&lt;CorsairLedPosition&gt;](#CorsairLedPosition)</code>
    * [.close()](#CueSDK+close)

<a name="new_CueSDK_new"></a>

### new CueSDK([clear], [exclusive])
Create a Cue SDK object and do a handshake with the sdk.


| Param | Type | Default | Description |
| --- | --- | --- | --- |
| [clear] | <code>boolean</code> | <code>false</code> | If true, clear the all the leds. |
| [exclusive] | <code>boolean</code> | <code>false</code> | If true, enable exclusive mode. |

<a name="CueSDK+set"></a>

### cueSDK.set(led, [callback], [ids])
Set the led colors.

**Kind**: instance method of <code>[CueSDK](#CueSDK)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| led | <code>[Array.&lt;CorsairLedColor&gt;](#CorsairLedColor)</code> &#124; <code>number</code> &#124; <code>string</code> |  | The key id with rgb values as an array. |
| [callback] | <code>[setCallback](#setCallback)</code> |  | The callback ran after completing the asynchonous request. |
| [ids] | <code>boolean</code> | <code>false</code> | If true, use the key ids as-is. |

<a name="CueSDK+setSync"></a>

### cueSDK.setSync(a, [ids])
Set multiple led colors synchronously.

**Kind**: instance method of <code>[CueSDK](#CueSDK)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| a | <code>[Array.&lt;CorsairLedColor&gt;](#CorsairLedColor)</code> |  | The key ids or names with rgb values as an array. |
| [ids] | <code>boolean</code> | <code>false</code> | If true, use the key ids as-is. |

<a name="CueSDK+setIndividualSync"></a>

### cueSDK.setIndividualSync(key, r, g, b, [ids])
Set an individual led colors synchronously.

**Kind**: instance method of <code>[CueSDK](#CueSDK)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| key | <code>number</code> &#124; <code>string</code> |  | The key id or name. |
| r | <code>number</code> |  | Red intensity value 0..255 |
| g | <code>number</code> |  | Green intensity value 0..255 |
| b | <code>number</code> |  | Blue intensity value 0..255 |
| [ids] | <code>boolean</code> | <code>false</code> | If true, use the key ids as-is. |

<a name="CueSDK+setAsync"></a>

### cueSDK.setAsync(a, callback, [ids])
Set multiple led colors synchronously.

**Kind**: instance method of <code>[CueSDK](#CueSDK)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| a | <code>[Array.&lt;CorsairLedColor&gt;](#CorsairLedColor)</code> |  | The key id with rgb values as an array. |
| callback | <code>[setCallback](#setCallback)</code> |  | The callback ran after completing the asynchonous request. |
| [ids] | <code>boolean</code> | <code>false</code> | If true, use the key ids as-is. |

<a name="CueSDK+setIndividualAsync"></a>

### cueSDK.setIndividualAsync(key, r, g, b, callback, [ids])
Set an individual led colors synchronously.

**Kind**: instance method of <code>[CueSDK](#CueSDK)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| key | <code>number</code> &#124; <code>string</code> |  | The key id or name. |
| r | <code>number</code> |  | Red intensity value 0..255 |
| g | <code>number</code> |  | Green intensity value 0..255 |
| b | <code>number</code> |  | Blue intensity value 0..255 |
| callback | <code>[setCallback](#setCallback)</code> |  | The callback ran after completing the asynchonous request. |
| [ids] | <code>boolean</code> | <code>false</code> | If true, use the key ids as-is. |

<a name="CueSDK+fade"></a>

### cueSDK.fade(k, f, t, l, cb, [ids])
Fade multiple or individual leds.

**Kind**: instance method of <code>[CueSDK](#CueSDK)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| k | <code>number</code> &#124; <code>Array.&lt;number&gt;</code> |  | Key or arrray of keys to be faded. |
| f | <code>[color](#color)</code> |  | The starting color. |
| t | <code>[color](#color)</code> |  | The color to fade to. |
| l | <code>number</code> |  | Time to fade in miliseconds |
| cb | <code>[fadeCallback](#fadeCallback)</code> |  | The callback ran after completing the asynchonous request. |
| [ids] | <code>boolean</code> | <code>false</code> | If true, use the key ids as-is. |

<a name="CueSDK+fadeAsync"></a>

### cueSDK.fadeAsync(k, f, t, l, cb, [ids])
Fade multiple or individual leds.

**Kind**: instance method of <code>[CueSDK](#CueSDK)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| k | <code>Array.&lt;number&gt;</code> |  | Key or arrray of keys to be faded. |
| f | <code>[color](#color)</code> |  | The starting color. |
| t | <code>[color](#color)</code> |  | The color to fade to. |
| l | <code>number</code> |  | Time to fade in miliseconds |
| cb | <code>[fadeCallback](#fadeCallback)</code> |  | The callback ran after completing the asynchonous request. |
| [ids] | <code>boolean</code> | <code>false</code> | If true, use the key ids as-is. |

<a name="CueSDK+fadeIndividualAsync"></a>

### cueSDK.fadeIndividualAsync(k, f, t, l, cb, [ids])
Fade multiple or individual leds.

**Kind**: instance method of <code>[CueSDK](#CueSDK)</code>  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| k | <code>number</code> |  | Key or arrray of keys to be faded. |
| f | <code>[color](#color)</code> |  | The starting color. |
| t | <code>[color](#color)</code> |  | The color to fade to. |
| l | <code>number</code> |  | Time to fade in miliseconds |
| cb | <code>[fadeCallback](#fadeCallback)</code> |  | The callback ran after completing the asynchonous request. |
| [ids] | <code>boolean</code> | <code>false</code> | If true, use the key ids as-is. |

<a name="CueSDK+clear"></a>

### cueSDK.clear()
Set all leds to black.

**Kind**: instance method of <code>[CueSDK](#CueSDK)</code>  
<a name="CueSDK+getLeds"></a>

### cueSDK.getLeds() ⇒ <code>[Array.&lt;CorsairLedPosition&gt;](#CorsairLedPosition)</code>
Get the leds as reported by the CueSDK

**Kind**: instance method of <code>[CueSDK](#CueSDK)</code>  
**Returns**: <code>[Array.&lt;CorsairLedPosition&gt;](#CorsairLedPosition)</code> - l - An array containing the led's positions as reported by the sdk.  
<a name="CueSDK+close"></a>

### cueSDK.close()
Close the connection with the SDK and release all keys.

**Kind**: instance method of <code>[CueSDK](#CueSDK)</code>  
<a name="CorsairLedId"></a>

## CorsairLedId : <code>number</code>
The id of a led on the keyboard

**Kind**: global typedef  
<a name="CorsairAccessMode"></a>

## CorsairAccessMode : <code>number</code>
The access mode to be reported to the SDK.

**Kind**: global typedef  
<a name="CorsairError"></a>

## CorsairError : <code>number</code>
A error code as reported by the SDK.

**Kind**: global typedef  
<a name="color"></a>

## color : <code>Array</code>
A rgb color

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| 0 | <code>number</code> | Red intensity value 0..255 |
| 1 | <code>number</code> | Green intensity value 0..255 |
| 2 | <code>number</code> | Blue intensity value 0..255 |

<a name="CorsairLedColor"></a>

## CorsairLedColor : <code>Array</code>
A rgb color with CorsairLedId included

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| 0 | <code>number</code> &#124; <code>string</code> | Key id or name. |
| 1 | <code>number</code> | Red intensity value 0..255 |
| 2 | <code>number</code> | Green intensity value 0..255 |
| 3 | <code>number</code> | Blue intensity value 0..255 |

<a name="CorsairLedPosition"></a>

## CorsairLedPosition
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| ledId | <code>[CorsairLedId](#CorsairLedId)</code> | The id of the led. |
| top | <code>number</code> | The key's distance from the top of the keyboard. |
| left | <code>number</code> | The key's distance from the left of the keyboard. |
| height | <code>number</code> | The key's height. |
| width | <code>number</code> | The key's width. |

<a name="CorsairProtocolDetails"></a>

## CorsairProtocolDetails : <code>Object</code>
The protocol details as reported by the SDK.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| sdkVersion | <code>string</code> | The version number of the SDK. |
| serverVersion | <code>string</code> | The version number of the server. |
| sdkProtocolVersion | <code>number</code> | The protocol version number. |
| serverProtocolVersion | <code>number</code> | The server's protocol version number. |
| breakingChanges | <code>boolean</code> | True if this update contained breaking changes. |

<a name="setCallback"></a>

## setCallback : <code>function</code>
This callback runs after the leds have been set asynchronously.

**Kind**: global typedef  
<a name="fadeCallback"></a>

## fadeCallback : <code>function</code>
This callback runs after the leds have been faded asynchronously.

**Kind**: global typedef  
