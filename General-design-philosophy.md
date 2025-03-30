
The overarching design philosophy of Docfd is that user friction should be minimal,
which is seen in the following main design objectives.

#### Docfd should not require users to remember key bindings by heart

Docfd is not necessarily an everyday tool, and should accommodate users who only use Docfd once in while.
And even for everyday users (including the author himself), there are still too many key bindings to remember Docfd in full.

To this end, Docfd uses a rotatable key binding info grid to address this difficulty without requiring users to consult
external documentation.

#### Users should be able to just start searching

If there are common mechanical processes that take up
users' time and effort frequently, e.g. PDF, DOCX text extraction,
jumping to specific line in text editor,
jumping to specific page in PDF viewer,
then Docfd should handle it in the best way possible.

#### Avoid reinventing worse wheels

If there are tools that can better handle a specific part of a workflow, e.g. fzf for file selection,
then Docfd should integrate with those tools.