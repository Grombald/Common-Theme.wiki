# What are CSS variables?
Variables can be used like variables in maths, just they usually are longer. Instead of putting a value in the CSS, e.g. for a color or a background, you can put a variable. That is especially practical if you want to set multiple things to the same value; you just set them all to the same variable. Changing this value, changes it in each iteration. Variables are given their values like any other property, usually variables are declared in the :root selector, so also in the Common Theme.

## How to use variables in custom themes?
For the untrained CSS user that means, that instead of knowing what a property and a selector are, and instead of finding them in the CSS, they can just copy the variables to their custom theme or CSS module they are working on and change their values by declaring them anew. Most custom themes do little more than recoloring the Sigma-9 theme, for which variables may be enough in some cases, or at least a big enhancement to make things much easier.

If you are making a theme just based on variables, older browsers that do not support them yet will not display it right. 


# Prefixes
All Common Theme variables begin with `--ct` followed by one of the following prefixes to indicate the nature and dimension of the variable:

    _bg_ = Background [color or URL, belongs to a *background* property]
    _brd_ = Border [width style color - belongs to a *border* property]
    _cnt_ = Content [
    _col_ = Color [only color values]
    _dim_ = Dimension
    _fnt_ = Font family
    _fns_ = Font size
    _shd_ = Shadow
    _m_ = For mobile

It is advised to use the prefix `_c_` or another custom prefix if you add own variables, to prevent accidentally overlapping variables.
 
# List of variables and default values
By time, descriptions will be added to the variables.

**1 Common**

    --ct_bg_body: #fff;
    --ct_col_body-txt: #333;
    --ct_col_h1-txt: #901;
    --ct_col_link: #b01;
    --ct_col_link-visited: #824;
    --ct_col_link-newpage: #d61;
 
**2 Header**

    --ct_bg_header-image: url('/local--files/component:theme/body_bg.png');
    --ct_bg_header-logo: url('/local--files/component:theme/logo.png'); 
    --ct_fnt_header-txt: BauhausLTDemi, Arial, sans-serif;
    --ct_col_header-txt: #eee;
    --ct_col_slogan-txt: #f0f0c0;
    --ct_shd_header-txt: 3px 3px 5px #000;
    --ct_shd_slogan-txt: 1px 1px 1px rgba(0,0,0,.8);
    --ct_fns_header-txt: 180%;
    --ct_fns_slogan-txt: 100%;    
 
**2 Account menu**

    --ct_col_account-menu-txt: #aaa;
    --ct_col_account-menu-link: #ddd;
    --ct_col_account-submenu-link: #700;
 
**2 Search box**

    --ct_col_searchbox-txt: #ccc;
    --ct_brd_searchbox-border: solid 1px #999;
    --ct_col_searchbox-highlight: #fff;
    --ct_brd_searchbox-highlight: solid 1px var(--ct_col_searchbox-highlight);
    --ct_col_searchbox-gradient-1: #300;
    --ct_col_searchbox-gradient-2: #633;
    --ct_col_searchbox-gradient-3: #966;
    --ct_col_searchbox-gradient-4: #c99;
    --ct_dim_searchbox-border-radius: 5px;
 
**2 Topbar**

    --ct_col_topbar-txt: #fff;
    --ct_col_topbar-link: #a01;
    --ct_bg_topbar-item: #eee;
    --ct_bg_topbar-item-highlight: #fff;
    --ct_brd_topbar-menu: solid 1px #666;
    --ct_brd_topbar-menu-hover: solid 1px #ddd;
    --ct_brd_topbar-item: solid 1px rgba(64,64,64,.1);
    --ct_brd_topbar-item-hover: solid 1px rgba(64,64,64,1);
    --ct_bg_topbar-home: url('/local--files/component:theme/home_fff.png');
    --ct_bg_topbar-home-hover: url('/local--files/nav:side/home.png');
 
**2 Sidebar**

    --ct_col_sidebar-elements: #600;
    --ct_brd_sidebar-elements: 1px solid var(--ct_col_sidebar-elements);
    --ct_bg_sidebar-default: #fff;
    --ct_col_sidebar-subtext: #666;
    --ct_dim_sidebar-border-radius: 10px;
    --ct_bg_sidebar-expand: url('/local--files/nav:side/expand.png');
    --ct_bg_sidebar-collapse: url('/local--files/component:theme/collapse.png');
    --ct_dim_sidebar-link-images: 30px;
 
**3 Footer**

    --ct_bg_footer: #444;
    --ct_col_footer-txt: #bbb;
    --ct_col_footer-link: #fff;
 
**4 Content area**

    --ct_col_page-title: var(--ct_col_h1-txt);
    --ct_col_page-title-border: #bbb;
    --ct_dim_text-indent: 2em;
 
**4 Rating-module**

    --ct_col_rate-primary: #633;
    --ct_brd_rate-primary: solid 1px var(--ct_col_rate-primary);
    --ct_col_rate-secondary: #fff6f0;
    --ct_col_rate-cancel: #966;
    --ct_col_rate-link-hover: #fffff0;
    --ct_col_rate-border-heritage: #ccc066;
    --ct_dim_rate-border-radius: 5px;
        --ct_dim_rate-cancel-border-radius: -moz-calc(var(--ct_dim_rate-border-radius) - 2px);
        --ct_dim_rate-cancel-border-radius: -webkit-calc(var(--ct_dim_rate-border-radius) - 2px);
    --ct_dim_rate-cancel-border-radius: calc(var(--ct_dim_rate-border-radius) - 2px);
        --ct_dim_rate-heritage-border-radius: -moz-calc(var(--ct_dim_rate-border-radius) + 3px);
        --ct_dim_rate-heritage-border-radius: -webkit-calc(var(--ct_dim_rate-border-radius) + 3px);
    --ct_dim_rate-heritage-border-radius: calc(var(--ct_dim_rate-border-radius) + 3px);
 
**4 Standard image block**

    --ct_brd_image-block: solid 1px #666;
    --ct_col_image-block-contrast: #eee;
 
**4 Tabview (YUI-Tabs)**

    --ct_col_tab-bg: #f5f5f5;
    --ct_col_tab-menu-bg-selected-txt: #fff;
    --ct_col_tab-menu-border: #444;
    --ct_col_tab-menu-bg: #d8d8d8 url('http://d3g0gp89917ko0.cloudfront.net/v--3b8418686296/common--theme/shiny/images/yuitabs.png');
    --ct_col_tab-menu-bg-hover: #d88 url('http://d3g0gp89917ko0.cloudfront.net/v--3b8418686296/common--theme/shiny/images/yuitabs.png') repeat-x left -1300px;
    --ct_col_tab-menu-bg-selected: #700 url('http://d3g0gp89917ko0.cloudfront.net/v--3b8418686296/common--theme/shiny/images/yuitabs.png') repeat-x left -1400px;
 
**4 Other page elements**

    --ct_col_blockquote-bg: #f4f4f4;
    --ct_brd_blockquote: 1px dashed #999;
    --ct_col_code-bg: #f7f7f7;
    --ct_col_code-border: #ddd;
 
**7 Responsive Web Design**

    --ct_col_m_sidebar-bg: #b88686;
    --ct_brd_m_sidebar: 1px solid #dedede;
    --ct_brd_m_sidebar-right: 1px solid #936b6b;
    --ct_col_m_sidebar-button-bg: #fff;
    --ct_col_m_sidebar-button-txt: #888;
    --ct_brd_m_sidebar-button: 0.2em solid var(--ct_col_m_sidebar-button-txt);
    --ct_shd_m_sidebar-button: 0px 0px 20px 3px rgba(153,153,153,1);