## Lensing Intro

<ol type="l">

<li><strong>Lensing</strong>: an interactive lens tooling kit for [1] HMS and LSP collab. 
<a href="https://www.cycif.org/data/">CyCIF</a> and 
<a href="https://vcg.seas.harvard.edu/publications/facetto">Facetto</a>, and [2] (maybe) general use as an 
<a href="https://openseadragon.github.io">OpenSeadragon</a> plugin.</li>
<br>

<ol type="a">
<li><em><strong>What is an interactive lens?</strong> a &ldquo;lightweight tool to solve a localized visualization problem by temporarily altering a selected part of the visual representation of the data.&rdquo; (C. Tominski, S. Gladisch, U. Kister, R. Dachselt and H. Schumann 2017)</em></li>
<br>
<ol>
<li>Might add: a strategy for merging relevant components within the focus area into a single structure.</li>
<li>Useful when: working with a big macro with lots of micros.</li>
</ol>
<br>
<li><em><strong>Why use them here?</strong><em> for pathologists, to allow focused exploration of tissue samples and to offer contextual insights through linked channel data.</li>
<br>
<ol>
<li>Types of lens: generic and domain-specific filters (changing style) and magnifiers (changing scale)</li>
<li>And also: integrated text and visuals from data.
</ol>
</ol>

<br>
<li><strong>Initial implementation</strong>: fitting into the toolbar and connecting to the tools of the
<a href="https://www.cycif.org/software/minerva">Minerva software suite</a>.</li>

<br>
<ol type="a">
<li>Check out a <a href="https://www.cycif.org/data/">Minerva story</a>.</li>
<br>
<img width="800" src="https://user-images.githubusercontent.com/36556988/84842773-005ab300-b014-11ea-87b3-76c99bc066a4.png">
</ol>

<br>
<li><strong>Startup playground</strong>: before fitting into Minerva, the software is being developed as an OpenSeadragon plugin to establish essential features.</li>

<br>
<ol type="a">
<li>This simple application will soon become the demo, and the lensing code will be re-organized as an NPM module.</li>
<br>
<img width="800" src="https://user-images.githubusercontent.com/36556988/84843661-811aae80-b016-11ea-803b-906801079a35.png">
<br>
<br>
<li>Major generic development tasks:</li>
<br>
<ol>
<li>Performing magnification and distortion that preserves underlying image quality.</li>
<li>Manipulating pixel values (via filtering), perhaps also w modern CV insights.</li>
<li>Offering helpful/supporting text and visuals.</li>
<li>Connecting user exploration with underlying data and peripheral functionality.</li>
</ol>
<br>
<li>Domain-specific tasks: <em>TBD - need to talk to the users</em></li>
</ol>

<br>
<li>References</li>
<ol>
<li>Tominski, C, Gladisch, S, Kister, U, Dachselt, R, & Schumann, H. (2017). Interactive Lenses for Visualization: An Extended Survey. Computer Graphics Forum, 36(6), 173-200.</li>
</ol>

</ol>