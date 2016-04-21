# Overview
The **G11 Multi-Band Filter Board**, "G11 Multi BP/LPF," or "G11 All Band Switching" board, allows the Genesis G11 to have **general coverage receive from approximately 900KHz to 60MHz.** It also **enables transmit** on the following bands:
<table border="0" cellpadding="1" cellspacing="1" style="width: 500px;" summary="G11 BPF Bands">
	<tbody>
		<tr>
			<th>Bank Number</th>
			<th>Range (MHz)</th>
			<th>Ham Bands (&lambda;, meters)</th>
		</tr>
		<tr>
			<td>1</td>
			<td>1.5-2.5</td>
			<td>160</td>
		</tr>
		<tr>
			<td>2</td>
			<td>2.5-4.7</td>
			<td>80</td>
		</tr>
		<tr>
			<td>3</td>
			<td>4.7-8</td>
			<td>60, 40</td>
		</tr>
		<tr>
			<td>4</td>
			<td>8-12</td>
			<td>30</td>
		</tr>
		<tr>
			<td>5</td>
			<td>12-19</td>
			<td>20, 17</td>
		</tr>
		<tr>
			<td>6</td>
			<td>19-34</td>
			<td>15, 12, 10</td>
		</tr>
		<tr>
			<td>7</td>
			<td>34-59</td>
			<td>6</td>
		</tr>
	</tbody>
</table>

Inputs and outputs are bidirectional, and the banks of the G11 are switched via commands issued to the G11's microcontroller.

# Schematics
## Power and Control
![Power and Control](https://cdn.rawgit.com/baitisj/genesis-doc/master/schematics/G11%20Multi-Band%20Filter%20Board/G11%20Multi-Band%20Filter%20Power%20and%20Control.svg)

## Bandpass Filters
![Bandpass filters](https://cdn.rawgit.com/baitisj/genesis-doc/master/schematics/G11%20Multi-Band%20Filter%20Board/G11%20Multi-Band%20Bandpass%20Filters.svg)

## Low-pass Filters
![Low-pass Filters](https://cdn.rawgit.com/baitisj/genesis-doc/master/schematics/G11%20Multi-Band%20Filter%20Board/G11%20Multi-Band%20Low%20Pass%20Filters.svg)

# Images
## Installed and connected, in-situ
![G11 Multi Band Filter Board, Installed (in enclosure)](https://cdn.rawgit.com/baitisj/genesis-doc/master/product-images/g11-multi-band-filter-board-in-situ.jpg)

## Rendered image of PCB
![G11 Multi Band PCB](https://cdn.rawgit.com/baitisj/genesis-doc/master/product-images/g11-multi-band-board-rendered.jpg)