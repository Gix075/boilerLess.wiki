# Variables
Complete list of all LESS variables that you can find and customize in **boilerLess-variables.less**

### Global Vars

| Var Name  | Default Value | Description |
| ------------- | ------------- | ------------- |
| **@body-margin**  | 40px  | _body_ element margins  |
| **@body-padding**  | 40px  | _body_ element padding |
| **@margin**  | 40px  | Standard padding |
| **@padding**  | 40px  | Standard margins |
| **@hr-height**  | 1px  | _hr_ element height |
| **@hr-border**  | 1px solid @gray-light  | _hr_ element border-top|
| **@hr-padding**  | 0  | _hr_ element padding |
| **@hr-margin**  | @margin/2 0  | _hr_ element margin|
| **@text-selection-color**  | @gray-light | selected text color |
| **@text-selection-shadow**  | none | selected text shadow |

***

### Link Vars
| Var Name  | Default Value | Description |
| ------------- | ------------- | ------------- |
| **@link-color**  | @gray-middle  | Common link color  |
| **@link-decoration**  | none  | Common link text-decoration |
| **@link-hover-color**  | @gray-light  | *hover* status link color |
| **@link-hover-decoration**  | underline | *hover* status link text-decoration|
| **@link-active-color**  | @gray-light | *active* status link color |
| **@link-active-decoration**  | none | *active* status link text-decoration |
| **@link-visited-color**  | @gray-light  | *visited* status link color |
| **@link-visited-decoration**  | none  | *visited* status link text-decoration|
| **@link-focus-color**  | @gray-light | *focus* status link color  |
| **@link-focus-outline**  | thin dotted transparent  | *focus* status link outline |


***

### Typography Vars

#### Base font and general settings vars
| Var Name  | Default Value | Description |
| ------------- | ------------- | ------------- |
| **@font-family-base**  | 'Arial',sans-serif  | Font Family  |
| **@font-size-base**  | 16px  | Standard font size |
| **@font-size-small-base**  | 0.8em  | Standard font reduction for _small_ element |
| **@font-weight-base**  | 400  | Standard font weight|
| **@font-color-base**  | @gray-dark  | Common font color |
| **@line-height-base**  | 1em  | Generic line-height |
| **@font-1**  | 'Arial'  | a custom font |
| **@font-2**  | 'Georgia'  | a custom font |

#### Headings vars

| Var Name  | Default Value | Description |
| ------------- | ------------- | ------------- |
| **@H-small**  | 0.8em | Global font reduction for _small_ element inside H*  |
| **@H-small-color**  | @gray-middle  | Global H _small_ element color |
| **@H-color**  | inherit  | Global H color |
| **@H-margin**  | 0 0 0.5em 0  |  Global H margin |
| **@H-padding**  | 0  |  Global H padding |
| **@H-weight**  | 700 |  Global H font-weight |
| **@H-line-height**  | 1em  | Global H line-height |
| **@H-font-family**  | @font-1  | Global H font-family |
| **@H1-size**  | 2.2em  | Global H1 font-size|
| **@H2-size**  | 2em  | Global H2 font-size|
| **@H3-size**  | 1.8em  | Global H3 font-size|
| **@H4-size**  | 1.5em  | Global H4 font-size|
| **@H5-size**  | 1.3em  | Global H5 font-size|
| **@H6-size**  | 1.2em  | Global H6 font-size|

#### Paragraph Vars
| Var Name  | Default Value | Description |
| ------------- | ------------- | ------------- |
| **@p-padding**  | 0 | Global _P_ element padding  |
| **@p-margin**  | 0 0 1em 0  | Global _P_ element margin |
| **@p-line-height**  | 1.2em  | Global _P_ element line-height |
| **@p-small**  | @font-size-small-base | Global font reduction for _small_ element inside P* |

#### Font Utilities Vars
| Var Name  | Default Value | Description |
| ------------- | ------------- | ------------- |
| **@font-weight-light**  | 300 | light font-weight  |
| **@font-weight-normal**  | 400  | normal font-weight |
| **@font-weight-medium**  | 500 | medium font-weight |
| **@font-weight-bold**  | 700 | bold font-weight |
| **@font-weight-heavy**  |900 | heavy font-weight |
| **@font-size-xsmall**  | 0.5em | xsmall font-size  |
| **@font-size-small**  | 0.8em  | small font-size |
| **@font-size-medium**  | 1.2em | medium font-size |
| **@font-size-large**  | 1.5em | large font-size |
| **@font-size-xlarge**  | 1.8em | xlarge font-size |

***

### Form Vars
| Var Name  | Default Value | Description |
| ------------- | ------------- | ------------- |
| **@inp-color**  | inherit | *input* element text color  |
| **@inp-border**  | 1px solid @gray-light  | *input* element border|
| **@inp-radius**  | 6px | *input* element border-radius |
| **@inp-padding**  | @padding/8 | *input* element padding |
| **@inp-margin**  | 0 0 @margin/8 0 | *input* element margin |
| **@label-color**  | inherit | *label* element text color  |
| **@label-weight**  | @font-weight-bold | *label* element font-weight |
| **@label-padding**  | @padding/8 | *label* element padding |
| **@label-margin**  | 0 | *label* element margin |
| **@placeholder-color**  | @gray-light | input *placeholder* color |
| **@placeholder-size**  | 1em | input *placeholder* font-size |
| **@placeholder-weight**  | @font-weight-light | input *placeholder* font-weight |


***

### Colors

#### B&W
Black, White and Grays

| Var Name  | Default Value | Description |
| ------------- | ------------- | ------------- |
| **@white**  | #fff | your custom white |
| **@black**  | #050505| your custom black|
| **@gray-light**  | #ccc | your custom gray(light) |
| **@gray-middle**  | #555 | your custom gray(middle) |
| **@gray-dark**  | #333 | your custom gray(dark) |

#### Custom colors
You can add all other colors you need.

| Var Name  | Default Value | Description |
| ------------- | ------------- | ------------- |
| **@color-1**  | #086ed3 | Custom Color 1 |
| **@color-2**  | #ef9609 | Custom Color 2 |
| **@color-3**  | #2d9124 | Custom Color 3 |


