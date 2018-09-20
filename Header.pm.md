# NAME

VCF::Header - A Perl module to parse and manipulate VCF file headers and meta
information lines.

# VERSION

Version 0.01

# SYNOPSIS

VCF::Header provides methods for parsing, validating, manipulating and writing
VCF file headers and meta-information lines based on the VCF file 
specifications. A VCF::Header object can be initialized by providing a VCF file
as a single input, or by providing a hash with parameters with the following 
posssible keys: `file`, `data`, `validation`.

`file` is a valid, existing VCF file, `data` is a hash with header data. To
see an example, just parse a VCF file and inspect the has returned by the
function `get_header`. If both `file` and `data` are provided, `file` will
be used. `validation` sets the header validation strictness.

There are three validation levels in VCF::Header:

- **basic**: When validation is `'basic'`, only very essential validation
procedures are performed, such as basic content checks (e.g. that the required
attributes do exist in the VCF header and meta-info lines).
- **relaxed**: When validation is `'relaxed'`, additional checks are performed.
For example, while when validation is `'basic'` the ##contig meta-info lines
may not exist. The relaxed validation may prove useful in cases of heavily 
customized applications which rely on the basics of the VCF format though.
- **'strict'**: When validation is `'strict'`, VCF::Header performs as many 
validation steps as possible in order to comply with each VCF format version 
specs.

If validation parameter is not provided, the strict validation is performed by
default.

Usage:

    use VCF::Header;
    
    # Parse from file
    my $header = VCF::Header->new($file);
    $header->parse; # Simple parsing
    $header->parse_and_validate; # Parsing and strict validation
    
    # Parse from data
    my $hdata = $header->get_header;
    my $new_header = VCF::Header->new({
        'data' => $hdata,
        'validation' => "relaxed"
    });

# SUBROUTINES/METHODS

## new

The VCF::Header object constructor. It accepts an existing VCF file.

    my $header = VCF::Header->new({
        'file' => 'my_variant.vcf'
    });

## parse

VCF::Header object simple OO parsing of a VCF file header and meta-info lines. 
This method does not perform any essential validations. The user may need to 
add a header element and validate next. If validation is desired, `'parse'`
should be followed by the `validate` method.

    $header->parse;
    # If separate validation 
    # $header->validate;

## validate

VCF::Header object validation of a VCF file header and meta-info lines. This
method performs header field validations according to each supported file
format specifications and according to validation level. It can be used when
parsing and validating at separate stages, e.g. when a meta-info line must be
added in the VCF header.

    $header->validate;

## parse\_and\_validate

VCF::Header object parsing of a VCF file header and meta-info lines. This
method performs header field validations according to each supported file
format specifications and according to validation level.

    $header->parse_and_validate;

## parse\_sample\_names

This function parses a VCF file up to the point where #CHROM is found and from
this line it returns an array reference with the available samples in the VCF
file

$header->parse\_sample\_names;

## add

Validates a new meta-info line and adds it to the VCF header object. The first
argument is a hash with the meta-info line elements to be added. The second is
the type of meta-info in **lowercase**.

    my $add_info = {
        'ID' => "MYANN",
        'Number' => ".",
        'Type' => "String",
        'Description' => "My annotation elements"
    };
    $header->add($add_info,"info");
    
    my $add_form = {
        'ID' => "MYFOR",
        'Number' => 1,
        'Type' => "Float",
        'Description' => "My format elements"
    };
    $header->add($add_form,"format");
    
    my $add_filt = {
        'ID' => "MYFIL",
        'Description' => "My filter QUAL>20 & DP>100"
    };
    $header->add($add_filt,"filter");

## change

Change the attributes of a current meta-information. This function does **not**
validate the VCF records if the change of a header element breaks a certain 
data type. This should be done by the respective VCF::Record facilities. Also,
this function will **not** add new keys and values to an existing meta-info line.
For example if an _INFO_ record has _ID_, _Number_, _Type_ and 
_Description_ keys with respective values, a new potential key _MyDescription_
will not be added as it may violate the VCF _fileformat_ attribute. Finally,
the _fileformat_ attribute cannot be changed.

The `change` method must generally be used with much caution.

    my $with = {
        'id' => 'DP',
        'key' => 'Description',
        'value' => 'New description'
    };
    $header->change("INFO",$with);
    
    my $with = "20170630"
    $header->change("fileDate",$with);

## write

VCF::Header writing to file. The `output` method must be called first or a
valid filehandle must be provided.

    $header->write;

## output

Opens a file for writing the parsed/manipulated VCF header. Essentially a wraper
over Perl's `open`. The second argument determines the writing mode, which is
one of `'new'` (default) or `'append'`.

    $header->output('header.vcf');

## done

Closes the file where VCF header is written. Essentially a  wraper over Perl's
`close`.

    $header->done;

## get\_header

Returns a simple hash with the VCF header fields.

    my $header = $header->get_header;
    

TODO: Add documentation (the field names)

## get

VCF::Header object getter

    my $param_value = $header->get("param_name");
    

TODO: Validate that the parameter to be got is valid

## set\_header

Sets the actual parsed header content of the VCF file (a hash) either 
after parsing or constructed manually.

    my $file = 'my_variants.vcf';
    my $my_header = &parse_vcf_header($file);
    $header->set_header($my_header);
    

## set

VCF::Header object setter

    $header->set("param_name","param_value");
    

TODO: Validate that the parameter to be set is valid

# AUTHOR

Panagiotis Moulos, `<pmoulos at hybridstat.gr>`

# BUGS

Please report any bugs or feature requests to GitHub package issues.

# SUPPORT

You can find documentation for this module with the perldoc command.

    perldoc VCF::Header

# ACKNOWLEDGEMENTS

People at [HybridStat](http://www.hybridstat.com)

# LICENSE AND COPYRIGHT

Copyright 2018 Panagiotis Moulos.

This program is distributed under the MIT (X11) License:
[http://www.opensource.org/licenses/mit-license.php](http://www.opensource.org/licenses/mit-license.php)

Permission is hereby granted, free of charge, to any person
obtaining a copy of this software and associated documentation
files (the "Software"), to deal in the Software without
restriction, including without limitation the rights to use,
copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following
conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES
OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR
OTHER DEALINGS IN THE SOFTWARE.
