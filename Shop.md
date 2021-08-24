# Personnalisations des modèles

## Commande (offre, ARC, facture) / Order

### Adresse d'expédition (voir dans les réglages du Shop)

| Clé          |  Exemple| 
| --------        | -------- | 
| Nom de l'entreprise | `#{settings:companyName}` | 
| Rue | `#{settings:companyAddress.street}` | 
| NPA | `#{settings:companyAddress.zip}` | 
| Ville | `#{settings:settings:companyAddress.city}` | 
| Pays | `#{settings:companyAddress.country}` | 


### Adresse du récepteur de la commande (facturation)

| Clé          |  Exemple| 
| --------        | -------- | 
| Nom de l'entreprise | `#{customer:fullName}` | 
| Nom du contact | `#{customerContact:fullName}` | 
| Rue | `#{order:billingAddress.street}` | 
| NPA | `#{order:billingAddress.zip}` | 
| Ville | `#{order:billingAddress.city}` | 
| Pays | `#{order:billingAddress.country}` | 
| TVA| `#{customer:metadata:Ide européen}` | 
| Conditions règlement | `#{customer:metadata:Conditions règlement}` |


### Adresse du récepteur de la commande (livraison)
| Clé          |  Exemple| 
| --------        | -------- | 
| Nom de l'entreprise | `#{customer:fullName}` | 
| Nom du contact | `#{customerContact:fullName}` | 
| Rue | `#{order:deliveryAddress.street}` | 
| NPA | `#{order:deliveryAddress.zip}` | 
| Ville | `#{order:deliveryAddress.city}` | 
| Pays | `#{order:deliveryAddress.country}` | 
| Description de livraison | `!{order:deliveryAddress.description}` |

***

### Variable des commandes

| Clé          |  Exemple| 
| --------        | -------- | 
| Annulé le | `#{order:canceledAt:date:DD/MM/YYYY}` | 
| Comandé le | `#{order:orderedAt:date:DD/MM/YYYY}` | 
| Date des conditions acceptées | `#{order:acceptedTermsDate:date:DD/MM/YYYY}` | 
| Date de livraison estimée (ARC) | `#{order:estimatedDeliveryDate:date:DD/MM/YYYY}` | 
| Devise | `#{order:currency}` | 
| Facturé | `#{order:invoiced}` | 
| Facturé le | `#{order:invoicedAt:date:DD/MM/YYYY}` | 
| Ignorer les taxes | `#{order:ignoreTaxes}` | 
| Mode de paiement | `#{order:paymentMethod}` | 
| N° offre/ARC/commande | `#{order:orderNb}` | 
| Offre du | `#{order:quotedAt:date:DD/MM/YYYY}` | 
| Statut | `#{order:status}` | 
| Type de livraison | `#{order:deliveryType}` | 
| Coupon | `#{order:coupon}` | 
| Code du coupon | `#{order:couponCode}` | 
| Montant du coupon | `#{order:couponAmount}` | 
| Type du coupon | `#{order:couponType}` | 
| Valeur du coupon | `#{order:couponValue}` | 
| Nomenclature validée | `!{order:allPartsValidated:eq:true:Les pièces sont validées}` | 
| Nomenclature ne sont pas validée | `!{order:allPartsValidated:eq:false:Les pièces ne sont pas validées}` | 
| Pas de nomenclature | `!{order:allPartsValidated:eq:undefined:Pas d'infos}` | 
| Métadonnées | `#{order:metadata:nº commande client}` | 
| Réf client | `#{order:metadata:Customer request reference}` | 
| Garantie| `#{order:metadata:Warranty}` | 
| Condition de payement| `#{order:metadata:Payment condition}` | 
| Validité offre| `#{order:metadata:Offer validity period}` | 
| Remarque offre| `#{order:metadata:Note offer}` | 
| Crédit digital restant | `!{order:digitalCreditLeft:round:2} ` | 

***

### Ligne des produits (uniquement)

| Clé          |  Exemple| 
| --------        | -------- | 
| Nom du produit | `#{product:name}` | 
| Description (fiche produit) | `#{product:description}` | 
| Brève Description | `#{product:shortDescription}` | 
| Description (fiche commande) | `!{orderedProduct:description}` | 
| Position | `#{product:position}` | 
| Type du produit | `#{product:productType}` | 
| Quantité | `#{product:quantity}` | 
| Quatité dans la livraison | `#{product:quantityInDelivery}` | 
| Prix manuel | `#{product:manualPrice}` | 
| Prix HT | `#{product:fullPrice}` | 
| Prix TTC | `#{product:fullPriceTTC}` | 
| Prix payé HT | `#{product:paidPrice}` | 
| Prix payé TTC | `#{product:paidPriceTTC}` | 
| Prix du produit et options | `#{product:productAndOptionsPaidPrice}` | 
| Prix du produit et options TTC | `#{product:productAndOptionsPaidPriceTTC}` | 
| Statut du payement | `#{product:paymentStatus}` | 
| SKU | `#{product:sku}` | 
| Prix au poids | `!{orderedProduct:pricePerGram}.- /g`|
| Prix au poids | `!{orderedProduct:pricePer100Gram}.- les 100g`|
| Prix au poids | `!{orderedProduct:pricePerKg}.- le kg`|
| Prix au poids TTC | `!{orderedProduct:pricePerGramTTC}.- /g`|
| Prix au poids TTC | `!{orderedProduct:pricePer100GramTTC}.- les 100g`|
| Prix au poids TTC | `!{orderedProduct:pricePerKgTTC}.- le kg`|
| Poids | `!{orderedProduct:weightInGram}g`|
| Poids | `!{orderedProduct:weightInKg}kg`|


!{orderedProduct:description}


### Ligne des nomenclatures principales (uniquement)

| Clé          |  Exemple| 
| --------        | -------- | 
|Nom | `!{productPart:name}` |
|Description | `!{productPart:description}` |
|Description courte | `!{productPart:shortDescription}` |
|sku | `!{productPart:sku}` |
|upc | `!{productPart:upc}` |
|Type | `!{productPart:type}` |
|Est un packet | `!{productPart:isPackage}` |
|Quantité du packet | `!{productPart:packageQuantity}` |
|Unité | `!{productPart:unit}` |
|Group ID | `!{productPart:groupId}` |
|Metadata avec clé | `!{productPart:metadata:Puissance}` |
|Quantité | `!{productPart:quantity}` |


## Bulletin livraison / Delivery

| Clé          |  Exemple| 
| --------     | -------- | 
| Rue de livraison | `!{order:deliveryAddress.street}` |
| NPA livraison | `#{order:deliveryAddress.zip}` |
| Ville livraison | `#{order:deliveryAddress.city}` |
| Pays de livraison | `!{order:deliveryAddress.country}` |
| N° de livraison | `!{delivery:deliveryNb}` |
| Date de livraison | `!{delivery:deliveryDate:date:DD.MM.YYYY}` |
| Largeur | `#{delivery:width}` |
| Longeur | `#{delivery:length}` |
| Hauteur | `#{delivery:height}` |
| Poids | `#{delivery:weight}` |
| Package | `!{delivery:packaging}` |
| Instructions | `!{delivery:deliveryInstructions}` |
| Les date de péremption (DLC) | `#{productItem:expiryDates:join:,}` |
| La date la plus proche (DLC) | `#{productItem:expiryDate}` |
| Fournisseurs | `#{productItem:suppliers:join:,}` |
| N des lots | `#{productItem:lotNumbers:join:,}` |
| N de série | `#{productItem:serialIds:join:,}` |
| Poids | `!{productItem:weights:join:, }` |
| Poids par pièce | `!{productItem:averageWeight}` |
| Poids total | `!{productItem:totalWeight}` |






## Commande fournisseur / Supply Order

### Adresse fournisseur

| Clé          |  Exemple| 
| --------        | -------- | 
| Nom entreprise | `**#{supplyOrder:supplier.companyName}**` | 
| Nom du contact | `!{supplyOrder:supplierContact.fullName}` |
| Rue du fourn. | `!{supplyOrder:supplierAddress.street}` |
| NPA du fourn. |  `#{supplyOrder:supplierAddress.zip}` |
| Ville du fourn. | `#{supplyOrder:supplierAddress.city}` |
| Pays du fourn. | `!{supplyOrder:supplierAddress.country}` |

### Ligne de produits principale

| Clé          |  Exemple| 
| --------        | -------- | 
| Nom du produit | `#{productItem:product.name}` | 
| Nombre par livraison | `#{productItem:nbPerDeliveryText}` |
| Unité             | `#{productItem:product.unit}` |
| UPC | `!{productItem:product.upc}`|
| Taille | `!{product:metadata:Size}`|
| Poids | `!{product:refWeight}!{product:refWeightUnit}`|
| Nb/livraison | `#{productItem:nbPerDeliveryText}`|
| Metadata Taille   | `!{product:metadata:Size}` |

