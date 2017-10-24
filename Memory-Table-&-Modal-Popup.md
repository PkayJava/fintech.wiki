### Memory Table + Modal Popup
***
HTML Code

    <div wicket:id="{logic}Block" class="form-group">
        <wicket:container wicket:id="{logic}IContainer">
            <div class="box box-primary">
                <div class="box-body">
                    <table wicket:id="{logic}Table"></table>
                </div>
                <div class="box-footer">
                    <a wicket:id="{logic}AddLink" class="btn btn-default">Add</a>
                </div>
            </div>
            <div wicket:id="{logic}Popup" />
        </wicket:container>
    </div>
***
Java Code

    protected WebMarkupBlock {logic}Block;
    protected WebMarkupContainer {logic}IContainer;
    protected List<Map<String, Object>> {logic}Value;
    protected DataTable<Map<String, Object>, String> {logic}Table;
    protected ListDataProvider {logic}Provider;
    protected AjaxLink<Void> {logic}AddLink;
    protected ModalWindow {logic}Popup;
    protected List<IColumn<Map<String, Object>, String>> {logic}Column;
    protected String {logic}Item{Column}Value;

    protected void init{Logic}Block() {
        this.{logic}Block = new WebMarkupBlock("{logic}Block", Size.Twelve_12);
        this.form.add(this.{logic}Block);
        this.{logic}IContainer = new WebMarkupContainer("{logic}IContainer");
        this.{logic}Block.add(this.{logic}IContainer);
        this.{logic}Popup = new ModalWindow("{logic}Popup");
        this.{logic}IContainer.add(this.{logic}Popup);
        this.{logic}Popup.setOnClose(this::{logic}PopupClose);
        this.{logic}Value = new ArrayList<>();
        this.{logic}Column = new LinkedList<>();
        this.{logic}Column.add(new TextColumn(Model.of("{Column}"), "{column}", "{column}", this::{logic}Column));
        this.{logic}Column.add(new ActionFilterColumn<>(Model.of("Action"), this::{logic}Action, this::{logic}Click));
        this.{logic}Provider = new ListDataProvider(this.{logic}Value);
        this.{logic}Table = new DataTable<>("{logic}Table", this.{logic}Column, this.{logic}Provider, 20);
        this.{logic}IContainer.add(this.{logic}Table);
        this.{logic}Table.addTopToolbar(new HeadersToolbar<>(this.{logic}Table, this.{logic}Provider));
        this.{logic}Table.addBottomToolbar(new NoRecordsToolbar(this.{logic}Table));
        this.{logic}AddLink = new AjaxLink<>("{logic}AddLink");
        this.{logic}AddLink.setOnClick(this::{logic}AddLinkClick);
        this.{logic}IContainer.add(this.{logic}AddLink);
    }

    protected void {logic}Click(String column, Map<String, Object> model, AjaxRequestTarget target) {
        target.add(this.{logic}Table);
    }

    protected List<ActionItem> {logic}Action(String column, Map<String, Object> model) {
        List<ActionItem> actions = new ArrayList<>();
        actions.add(new ActionItem("delete", Model.of("Delete"), ItemCss.DANGER));
        return actions;
    }

    protected ItemPanel {logic}Column(String column, IModel<String> display, Map<String, Object> model) {
        throw new WicketRuntimeException("Unknown " + column);
    }

    protected void {logic}PopupClose(String elementId, AjaxRequestTarget target) {
        Map<String, Object> item = new HashMap<>();
        item.put("{column}", this.{logic}Item{Column}Value);
        this.{logic}Value.add(item);
        target.add(this.{logic}Table);
    }

    protected boolean {logic}AddLinkClick(AjaxLink<Void> link, AjaxRequestTarget target) {
        this.{logic}Item{Column}Value = null;
        this.{logic}Popup.setContent(new {LogicPopupClass}(this.{logic}Popup.getContentId(), this.{logic}Popup, this));
        this.{logic}Popup.show(target);
        return false;
    }