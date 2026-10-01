<odoo>
  <record id="group_crear_producto" model="res.groups">
    <field name="name">Puede crear productos</field>
  </record>

  <record id="rule_crear_product_template" model="ir.rule">
    <field name="name">Solo grupo autorizado crea productos (plantilla)</field>
    <field name="model_id" ref="product.model_product_template"/>
    <field name="domain_force">[(1,'=',1)] if user.has_group('mi_modulo.group_crear_producto') else [(0,'=',1)]</field>
    <field name="perm_read" eval="False"/>
    <field name="perm_write" eval="False"/>
    <field name="perm_unlink" eval="False"/>
    <field name="perm_create" eval="True"/>
  </record>

  <record id="rule_crear_product_product" model="ir.rule">
    <field name="name">Solo grupo autorizado crea productos (variante)</field>
    <field name="model_id" ref="product.model_product_product"/>
    <field name="domain_force">[(1,'=',1)] if user.has_group('mi_modulo.group_crear_producto') else [(0,'=',1)]</field>
    <field name="perm_read" eval="False"/>
    <field name="perm_write" eval="False"/>
    <field name="perm_unlink" eval="False"/>
    <field name="perm_create" eval="True"/>
  </record>
</odoo>
